# pjsocky control protocol

Version: **1.2.0** (tagged — this document is now append-only within the
1.x line: fields may be added, never removed or repurposed. Breaking
changes bump to 2.x and must be negotiable, see
[Versioning](#versioning)).

This document is the single source of truth for the wire protocol. Do not
let the C implementation grow behavior that isn't described here first.

## Design goals

- **Generic.** Nothing in this protocol is shaped around any one
  downstream consumer. It should read as sensible to anyone controlling a
  headless SIP audio/video endpoint.
- **Transparent and debuggable.** A human must be able to drive it with
  `socat - UNIX-CONNECT:/run/pjsocky.sock` and type JSON by hand.
- **Small.** One connection, one account, one call at a time in v1. See
  [Non-goals](#non-goals).

## Transport

- Default: Unix domain stream socket. Path is a daemon startup option
  (e.g. `/run/pjsocky.sock`), not part of this protocol.
- Optional (development builds only, off by default): TCP on loopback.
- Exactly **one control connection** is accepted at a time. If a second
  client connects while one is active, the daemon sends it a single
  [`error` event](#error) with `code: "connection_refused"` (no `hello`
  — its absence is itself the signal that this connection was never
  usable) and closes the connection. It does not evict the existing
  client.
- The daemon does not require authentication at the transport layer in
  v1 — the socket's filesystem permissions (or loopback-only binding) are
  the trust boundary. The daemon creates it mode `0600`, owner-only, so
  that boundary exists by default rather than depending on the process
  umask. This is a deliberate v1 scope limit, see
  [Open questions](#open-questions).

## Framing

Newline-delimited JSON (NDJSON): each message is exactly one JSON object
(RFC 8259) followed by a single `\n` (0x0A). No embedded newlines inside a
message — the JSON body must be serialized without pretty-printing.

- Max line length: 8192 bytes. A line exceeding this is a framing error
  (see [Errors](#errors)); the daemon closes the connection.
- Encoding: UTF-8.
- Implementation note: use `pjlib-util`'s `pj_json_parse`/`pj_json_write`
  (`pjlib-util/include/pjlib-util/json.h`) for both directions.

## Message envelope

There are exactly three message shapes on the wire. The presence/absence
of `id` is what distinguishes them — there is no separate `"type"` field.

### 1. Request (client -> daemon)

```json
{"id": "1", "cmd": "call.dial", "params": {"uri": "sip:100@example.com"}}
```

- `id` (string, required): client-assigned correlation token, echoed back
  in the response. Must be unique among the client's currently
  outstanding requests. Any string is legal (`"1"`, a UUID, etc.) — the
  daemon treats it as an opaque token, never interprets it.
- `cmd` (string, required): dotted command name, see [Commands](#commands).
- `params` (object, optional): command-specific arguments. Omit entirely
  for commands that take none (`{"id":"2","cmd":"status.get"}` is valid).

### 2. Response (daemon -> client, one per request)

Success:

```json
{"id": "1", "ok": true, "result": {"call_id": 0}}
```

Failure:

```json
{"id": "1", "ok": false, "error": {"code": "invalid_state", "message": "no account registered"}}
```

- `id` echoes the request's `id` exactly.
- `ok` (bool, required).
- `result` (object, present iff `ok:true`). `{}` if the command has no
  meaningful result.
- `error` (object, present iff `ok:false`): `code` (string, stable
  machine-readable token from the [Errors](#errors) table) and `message`
  (string, human-readable, not stable, do not pattern-match on it).

Responses are sent in the order the corresponding requests were fully
received. The daemon does not pipeline out of order.

### 3. Event (daemon -> client, unsolicited)

```json
{"event": "call_state", "data": {"call_id": 0, "state": "CONFIRMED", "last_status": 200}}
```

- No `id` field — this is exactly how a client distinguishes an event
  from a response. A message with `id` is a response; a message without
  `id` is an event. (`cmd`/`event` being mutually exclusive keys reinforces
  this but `id`'s presence is the authoritative discriminator.)
- `event` (string, required): dotted or snake event name, see
  [Events](#events).
- `data` (object, required, may be `{}`).

Events are not correlated to any request and are not acknowledged. A
client that isn't reading fast enough is responsible for its own socket
buffer; the daemon does not block indefinitely on a slow reader (see
[Backpressure](#backpressure)).

## Versioning

On connect, the daemon proactively sends a `hello` event before anything
else, with no request required:

```json
{"event": "hello", "data": {"protocol_version": "1.1.0", "daemon_version": "0.2.0.1786652435", "pjsip_version": "2.15.1"}}
```

- `protocol_version` follows semver against *this document*. Same major
  version = wire-compatible; a client should refuse to operate (or warn)
  against a daemon whose major version it doesn't recognize.
- Within a major version, only additive changes are made (new optional
  fields, new commands, new events). A client must ignore unknown fields
  and unknown event names rather than erroring.
- `daemon_version` is informational, not meaningful for compatibility
  decisions. It is `<release>.<build>`: three release components plus a
  build number, the Unix epoch at which the binary was configured. The
  release says what the daemon is, the build number says which copy — two
  binaries built from the same source at different times differ here, which
  is what makes a stale deployment visible in a log rather than invisible
  behind a release number that rarely moves. Clients should treat the whole
  thing as an opaque string; the shape may gain components.
- `pjsip_version` (added in 1.1.0) is the pjproject the daemon was built
  against (`pj_get_version()`), also informational. It is here because it
  is reachable nowhere else: a controller links no pjsip of its own, so
  without this field a SIP-stack fault in the field can be traced to a
  pjsocky release but not to the library underneath it. A 1.0.0 client
  will not know the field and must ignore it, per the additive rule
  above.

The same three fields are available on demand as
[`version.get`](#versionget) — `hello` is what the daemon volunteers on
connect, `version.get` is how a client that reconnected (or that started
after the daemon did) asks. Both are built from one place in the daemon
and always agree.

## Backpressure

All writes to the control socket (responses and events alike) share one
bounded write deadline (default 5000 ms; a daemon startup option, env
var `PJSOCKY_WRITE_TIMEOUT_MSEC`). If the client stops reading and the
socket buffer stays full past the deadline, the daemon declares the
client dead and drops the control connection — SIP processing
(including an active call, see [Robustness](#robustness)) is never
blocked indefinitely by a stalled controller.

Consequently events are not guaranteed delivery. A client that
reconnects after being dropped must resync by calling `status.get` /
`call.get_info`, which always reflect current state regardless of any
events missed.

(An earlier draft promised drop-oldest event queueing here, which was
never implemented. Replaced deliberately: a controller that stops
reading for seconds is broken, and silently dropping arbitrary events
would make recovery harder to reason about, not easier — dropping the
connection is detectable and forces an explicit resync.)

## Robustness

### Malformed input

How the daemon handles a request line it cannot answer with a normal
response:

| Input                                                               | Behavior |
|---------------------------------------------------------------------|----------|
| Valid JSON object with a string `id`, but `cmd` missing / unknown / `params` invalid | Normal error **response** (`bad_request` / `unknown_command` / `invalid_params`) — connection unaffected |
| Unparseable JSON, or valid JSON that isn't an object, or `id` missing / not a string | `error` **event** with `code: "bad_request"`; the connection stays open. Line framing is still intact, so the next line is parsed independently — one garbage line does not poison the session |
| Line longer than 8192 bytes (including an unterminated flood)       | `error` event with `code: "bad_request"`, then the daemon closes the connection. Framing can no longer be trusted: the remainder of the oversized line would otherwise be misread as new messages |
| Empty line                                                          | Same as unparseable JSON (`error` event, connection stays open) |

### Client disconnect (including mid-call)

The control connection and SIP state are deliberately independent: when
the control connection is lost — client crash, orderly close, or
dropped by the write deadline above — the daemon keeps running with all
SIP state intact. An active call stays up; a registration stays
registered; a configured account stays configured. Events that fire
while no client is connected are discarded.

Rationale: pjsocky's targets are unattended installations; a controller
crash must never tear down an in-progress call. A deployment that wants
"hang up when the controller dies" implements that in the controller's
supervisor on restart (`call.hangup_all` after resync).

On reconnect the client receives a fresh `hello` and must resync via
`status.get` (plus `call.get_info` if a call exists) rather than assume
it saw every event.

### Command timeouts

There are none, by design: every command is non-blocking. pjsua-lib's
call/registration/IM APIs return once the request is queued for SIP
processing, and outcomes arrive as events — no command's response waits
on the network. A client should still apply its own read timeout as
basic hygiene.

### pjsua callback errors

A failure to serialize or write an event (client gone mid-write, write
deadline hit) is logged and otherwise ignored: pjsua callbacks always
return normally, so SIP processing is never disturbed by control-plane
trouble. The daemon never exits because of a control-connection
problem; it exits only on SIGINT/SIGTERM or a fatal startup error.

## Errors

| `code`                 | Meaning                                                        |
|------------------------|------------------------------------------------------------------|
| `bad_request`          | Missing/invalid `cmd` (as a response); unparseable JSON or unusable `id` (as an `error` event — see [Robustness](#robustness)) |
| `unknown_command`      | `cmd` not recognized                                             |
| `invalid_params`       | `cmd` recognized, `params` fail validation for that command      |
| `invalid_state`        | Command not valid in current daemon/account/call state           |
| `not_found`            | Referenced `acc_id`/`call_id`/device id does not exist            |
| `pjsua_error`          | Underlying `pjsua_*` call returned non-`PJ_SUCCESS`; `message` carries `pj_strerror()` text |
| `connection_refused`   | Sent to a second concurrent connection attempt, then socket closed |
| `not_implemented`      | `params` are valid but ask for something the daemon does not do yet (added in 1.2.0) |
| `internal_error`       | Unexpected daemon-side failure                                    |

## Commands

Command params/results below list only the fields relevant to pjsocky's
v1 scope; underlying `pjsua_*` structs have more fields pjsocky does not
yet expose (kept deliberately minimal per `CONTEXT.md`).

### `ping`

Params: none. Result: `{}`. Trivial liveness check.

### `version.get`

Params: none.

Result:
```json
{
  "protocol_version": "1.1.0",
  "daemon_version": "0.2.0.1786652435",
  "pjsip_version": "2.15.1"
}
```
Exactly the `hello` event's `data`, on demand — see
[Versioning](#versioning) for what each field means and which are safe to
make compatibility decisions on (only `protocol_version`).

Added in protocol 1.1.0. A client that must work against a 1.0.0 daemon
should fall back to the `hello` it was sent on connect: an older daemon
answers this with `unknown_command`, and has no `pjsip_version` to give.

Valid in every daemon state and reads no SIP state, so unlike every other
command here it cannot return an error — "what are you" stays answerable
by a daemon too broken to answer anything else. Also the cheapest
liveness check that returns something worth reading; `ping` remains for
when you want no payload at all.

### `status.get`

Params: none.

Result:
```json
{
  "state": "idle",
  "acc_id": -1,
  "reg_status": 0,
  "call_id": -1
}
```
`state` is one of `idle | registering | registered | in_call`. `acc_id`/
`call_id` are `-1` (mirrors `pjsua`'s own `PJSUA_INVALID_ID`) when absent.
`reg_status` is the last SIP status code from `pjsua_acc_info.status`, `0`
if never registered.

### `device.list_audio`

Params: none.

Result:
```json
{
  "devices": [
    {"id": 0, "name": "default", "input_channels": 1, "output_channels": 2}
  ]
}
```
Wraps `pjsua_enum_aud_devs()` / `pjmedia_aud_dev_info` (`id`, `name`,
`input_count`, `output_count`).

### `device.list_video`

Params: none.

Result:
```json
{
  "devices": [
    {"id": 0, "name": "cam0", "driver": "v4l2", "dir": "capture"}
  ]
}
```
Wraps `pjsua_vid_enum_devs()` / `pjmedia_vid_dev_info` (`id`, `name`,
`driver`, `dir` one of `capture|render|capture_render`).

### `device.set_audio`

Params: `{"capture_id": 0, "playback_id": 0}` (both required, integers as
returned by `device.list_audio`). Wraps `pjsua_set_snd_dev2` with
`PJSUA_SND_DEV_NO_IMMEDIATE_OPEN`. Result: `{}`. Valid in any daemon state.

**Selecting a device does not open it.** Outside a call the choice is only
recorded; the hardware is opened when a call's media connects and closed
again about a second after the call ends, so it is open exactly while there
is audio to carry. During a call the switch takes effect immediately, as
before. Selecting while a device is open with no call in progress closes it
first — that state used to persist indefinitely and produce continuous
`Underflow` logging from pjmedia's delay buffers.

### `device.set_video`

Params: `{"capture_id": 0}` (required). Selects the capture device used by
subsequent `call.dial`/`call.answer` calls with `video:true`. Does not
itself open the device (rendering/capture opens at call media setup, per
`on_call_media_state`). Result: `{}`.

`capture_id` must name a device whose `device.list_video` `dir` includes
`capture`; anything else is rejected. The list also contains render-only
devices — on hardware with no display it always contains at least the
daemon's own null renderer — and selecting one of those is not a harmless
mistake: pjsua opens it in the capture direction regardless, never gets a
frame out of it, and the call then negotiates video, reports
`call_media_state` with `has_video: true`, and transmits nothing. A client
picking a device out of the list should filter on `dir` rather than rely on
this check.

### `account.configure`

Params:
```json
{
  "sip_uri": "sip:1000@example.com",
  "registrar_uri": "sip:example.com",
  "username": "1000",
  "password": "secret",
  "realm": "*"
}
```
All fields required except `realm` (defaults to `"*"`, matching
`pjsip_cred_info` wildcard convention). Wraps `pjsua_acc_add` with
`register_on_acc_add = PJ_FALSE` — configuring an account never implicitly
registers it. Calling this while an account already exists returns
`invalid_state` (`account.remove` first, see below) — v1 is single
account only.

Result: `{"acc_id": 0}`.

### `account.remove`

Params: none (operates on the single v1 account). Wraps
`pjsua_acc_del`. Valid only when not registered (`account.unregister`
first) — returns `invalid_state` otherwise. Result: `{}`.

### `account.register`

Params: none. Wraps `pjsua_acc_set_registration(acc_id, PJ_TRUE)`.
Returns immediately (`{}`); actual outcome arrives via the `reg_state`
event, not the response — registration is asynchronous SIP signalling
and the response only confirms the request was accepted for processing.
Returns `invalid_state` if no account configured.

### `account.unregister`

Params: none. Wraps `pjsua_acc_set_registration(acc_id, PJ_FALSE)`. Same
async-via-event caveat as `account.register`.

### `call.dial`

Params: `{"uri": "sip:100@example.com", "video": false}` (`video`
optional, default `false`). Wraps `pjsua_call_make_call`. Returns
`invalid_state` if not registered. Result: `{"call_id": 0}`. Call
progress arrives via `call_state`/`call_media_state` events.

### `call.answer`

Params: `{"call_id": 0, "code": 200, "video": false}` (`code` optional,
default `200`; `video` optional, default matches whether the incoming
offer had video — see [Open questions](#open-questions)). Wraps
`pjsua_call_answer2`. Result: `{}`.

### `call.hangup`

Params: `{"call_id": 0, "code": 486}` (`code` optional, default `486`
Busy Here for an active/incoming call the local side is rejecting; the
daemon does not attempt to infer a "more correct" code — caller decides).
Wraps `pjsua_call_hangup`. Result: `{}`.

### `call.hangup_all`

Params: none. Hangs up the current call if any (v1 is single-call); a
no-op returning `{}` if idle, not an error.

### `config.set_ring_timeout`

Params: `{"seconds": 30}` (required, integer >= 0). `0` disables the
ring timeout (the default) — an incoming call rings until the client
answers/hangs up or the remote cancels. A nonzero value auto-rejects an
unanswered incoming call with `480 Temporarily Unavailable` once it's
been ringing that long. Applies to future incoming calls; does not
affect one already ringing. Result: `{}`. See
[Open questions](#open-questions).

### `config.get_ring_timeout`

Params: none. Result: `{"seconds": 30}` — the value last set via
`config.set_ring_timeout`, or `0` if never set.

### `config.set_max_calls`

Added in protocol 1.2.0. Params: `{"max_calls": 1}` (required, integer
>= 1). How many calls the daemon holds at once. `1` is the default and
the only value implemented: an incoming call that arrives while any
other call exists — established, ringing, dialling, or still being torn
down — is rejected with `486 Busy Here` before the client hears of it.
No `incoming_call`, `call_state` or `call_media_state` event is sent for
it, so a client only ever sees the one call it is handling. `call.dial`
is not limited by this: a client may dial while its previous call is
still being torn down.

Any value above `1` fails with `not_implemented` — concurrent calls are
a [non-goal](#non-goals) of v1, and a client that asks for them is
built to rely on them, so it is refused rather than accepted and
ignored. `0` fails with `invalid_params`. Result: `{}`.

### `config.get_max_calls`

Added in protocol 1.2.0. Params: none. Result: `{"max_calls": 1}`.

### `im.send`

Params: `{"to": "sip:100@example.com", "content": "hello", "mime_type": "text/plain"}`
(`mime_type` optional, default `"text/plain"`). Wraps `pjsua_im_send`. This
is an out-of-dialog SIP MESSAGE — it is not tied to `call_id` and does not
require an active call. Returns `invalid_state` if no account is
registered.

Result: `{}`. As with `account.register`, the response only confirms the
request was accepted for processing — actual delivery outcome (SIP
success/failure response to the MESSAGE) arrives via the `message_status`
event, not the response. This mirrors `pjsua_im_send`'s own async design
(delivery status reported through `on_pager_status2`, not the call return
value).

### `im.typing`

Params: `{"to": "sip:100@example.com", "is_typing": true}` (both
required). Wraps `pjsua_im_typing` — an out-of-dialog composing
indication (RFC 3994), same "no dialog/call needed" model as `im.send`.
Returns `invalid_state` if no account is registered.

Result: `{}`. Fire-and-forget: there is no delivery-outcome event for
this (unlike `im.send`/`message_status`) — a composing indication is
inherently best-effort and pjsua does not report one back.

### `call.get_info`

Params: `{"call_id": 0}`. Wraps `pjsua_call_get_info`.

Result:
```json
{
  "call_id": 0,
  "state": "CONFIRMED",
  "last_status": 200,
  "last_status_text": "OK",
  "remote_info": "\"Alice\" <sip:100@example.com>",
  "has_audio": true,
  "has_video": false,
  "connect_duration_sec": 42,
  "audio_tx_packets": 2100,
  "audio_rx_packets": 2098
}
```
`state` is the string name of the `pjsip_inv_state` enum value (`NULL |
CALLING | INCOMING | EARLY | CONNECTING | CONFIRMED | DISCONNECTED`).

`<type>_tx_packets`/`<type>_rx_packets` are RTP packet counters from
`pjsua_call_get_stream_stat`, for `audio` and `video`. **A pair is present
only when the call has an active stream of that type** — absent is "no such
stream", which zero cannot express.

They answer the question `has_video` cannot: `has_video: true` means the
stream exists and SDP agreed, not that a picture is moving. If the far end
reports no video, read `video_tx_packets` twice a few seconds apart —
stuck at zero (or absent) means nothing is being produced on this side,
capture or encoder; climbing means the packets left the box and the far end
or the network owns the rest.

## Events

### `hello`
```json
{"event": "hello", "data": {"protocol_version": "1.1.0", "daemon_version": "0.2.0.1786652435", "pjsip_version": "2.15.1"}}
```
Sent once, immediately on connect, before any response. See
[Versioning](#versioning). The same data is available at any time as the
[`version.get`](#versionget) command.

### `error`
```json
{"event": "error", "data": {"code": "bad_request", "message": "not valid JSON"}}
```
A daemon-side problem that cannot be expressed as a response because
there is no valid request `id` to correlate it with. `code` comes from
the same table as response errors ([Errors](#errors)); `message` is
human-readable and not stable. Two producers in v1:

- `bad_request` — the preceding line was unparseable or had no usable
  `id`; see [Robustness](#robustness) for whether the connection
  survives.
- `connection_refused` — sent as the only message on a second
  concurrent connection, which is then closed; see
  [Transport](#transport).

### `reg_state`
```json
{"event": "reg_state", "data": {"acc_id": 0, "status": 200, "status_text": "OK", "registered": true}}
```
Fired from `on_reg_state2`. `status` is the SIP status code (0 if the
attempt never reached the network, e.g. DNS failure). `registered` is
`true` only if this attempt was a REGISTER (not an un-REGISTER) that got
a 2xx response - **not** the same thing as `pjsua_acc_info.has_registration`,
which just means "an account has a `reg_uri` configured" and is true
immediately after `account.configure`, before any registration attempt
happens. (An earlier draft of this doc conflated the two - the daemon
tracks the real state explicitly instead of deriving it from that flag.)

### `incoming_call`
```json
{"event": "incoming_call", "data": {"call_id": 0, "acc_id": 0, "from": "sip:200@example.com", "has_video": false}}
```
Fired from `on_incoming_call`. The daemon does **not** auto-answer. It
auto-*rejects* a call that would exceed `max_calls` (always, since 1.2.0:
see `config.set_max_calls` — no event is fired for that call at all), and
one that rings past a ring timeout configured via
`config.set_ring_timeout` (disabled, i.e. unbounded ring, by default).
Otherwise the client must call `call.answer` or `call.hangup`, and the
call rings until the client acts or the remote cancels.

### `call_state`
```json
{"event": "call_state", "data": {"call_id": 0, "state": "CONNECTING", "last_status": 180, "last_status_text": "Ringing"}}
```
Fired from `on_call_state` on every transition. When `state` is
`DISCONNECTED`, this is the terminal event for that `call_id` — no
further events reference it, and `call_id` may be reused by a later call.

### `call_media_state`
```json
{"event": "call_media_state", "data": {"call_id": 0, "has_audio": true, "has_video": false}}
```
Fired from `on_call_media_state`. May fire more than once per call (e.g.
media renegotiation) — always reflects current state, not a delta.

A call that negotiated video can lose it and keep going: if the video
capture device fails or stops producing frames (camera unplugged, a
format the device rejects), the daemon removes the video stream from the
call — a re-INVITE without the `m=video` line — and the call continues as
an audio call. The client sees this as another `call_media_state` with
`has_video` false; `call.get_info` then reports no video counters. The
call is never dropped for a video fault, and video is not retried on the
same call. The daemon logs one warning when this happens, not one per
failed frame.

### `incoming_message`
```json
{"event": "incoming_message", "data": {"from": "sip:200@example.com", "to": "sip:1000@example.com", "mime_type": "text/plain", "body": "hi"}}
```
Fired from `on_pager2` for an incoming out-of-dialog SIP MESSAGE. Not
correlated to any call — `call_id` is intentionally absent here (unlike
`pjsua`'s raw callback signature, which carries a `call_id` that is
`PJSUA_INVALID_ID` for out-of-dialog IM anyway; the protocol just omits
the field rather than exposing an always-invalid value).

### `message_status`
```json
{"event": "message_status", "data": {"to": "sip:100@example.com", "body": "hello", "status": 200, "reason": "OK"}}
```
Fired from `on_pager_status2`, reporting delivery outcome for a prior
`im.send`. `status` is the SIP status code for the MESSAGE transaction (0
if it never reached the network).

### `typing`
```json
{"event": "typing", "data": {"from": "sip:200@example.com", "to": "sip:1000@example.com", "is_typing": true}}
```
Fired from `on_typing2` for an incoming composing indication (RFC 3994).
Same shape reasoning as `incoming_message` — no `call_id` field, since
this is the out-of-dialog case (`on_typing2`'s `call_id` argument is
`PJSUA_INVALID_ID` here; in-dialog typing indications received during an
active call are a possible future addition, not handled in v1 - see
`pjsua_call_send_typing_ind`'s counterpart for *sending* one in-dialog,
also not exposed yet).

## Codecs

Audio: G.711 ulaw/alaw only. Video: H.264 only, via OpenH264. These are
build-time choices (`CMakeLists.txt` pins them explicitly, see
`CONTEXT.md`), not something a client selects over the protocol in v1 —
there is exactly one audio codec and one video codec compiled in, so
there is nothing to negotiate from the control protocol's point of view.
If a future requirement needs runtime codec selection (e.g. multiple
codecs compiled in, client picks per call), that's a protocol version
bump, not a v1 concern.

## Example session

```
-> (connect)
<- {"event":"hello","data":{"protocol_version":"1.1.0","daemon_version":"0.2.0.1786652435","pjsip_version":"2.15.1"}}
-> {"id":"1","cmd":"device.list_audio"}
<- {"id":"1","ok":true,"result":{"devices":[{"id":0,"name":"default","input_channels":1,"output_channels":2}]}}
-> {"id":"2","cmd":"account.configure","params":{"sip_uri":"sip:1000@example.com","registrar_uri":"sip:example.com","username":"1000","password":"secret"}}
<- {"id":"2","ok":true,"result":{"acc_id":0}}
-> {"id":"3","cmd":"account.register"}
<- {"id":"3","ok":true,"result":{}}
<- {"event":"reg_state","data":{"acc_id":0,"status":200,"status_text":"OK","registered":true}}
-> {"id":"4","cmd":"call.dial","params":{"uri":"sip:100@example.com"}}
<- {"id":"4","ok":true,"result":{"call_id":0}}
<- {"event":"call_state","data":{"call_id":0,"state":"CALLING","last_status":0,"last_status_text":""}}
<- {"event":"call_state","data":{"call_id":0,"state":"CONNECTING","last_status":200,"last_status_text":"OK"}}
<- {"event":"call_media_state","data":{"call_id":0,"has_audio":true,"has_video":false}}
<- {"event":"call_state","data":{"call_id":0,"state":"CONFIRMED","last_status":200,"last_status_text":"OK"}}
-> {"id":"5","cmd":"call.hangup","params":{"call_id":0,"code":200}}
<- {"id":"5","ok":true,"result":{}}
<- {"event":"call_state","data":{"call_id":0,"state":"DISCONNECTED","last_status":200,"last_status_text":"Normal call clearing"}}
```

## Non-goals

Deliberately out of scope for v1 (mirrors `CONTEXT.md`) — do not add
commands/events for these without updating the design decision there
first:

- Multiple accounts, multiple concurrent calls, call hold/transfer.
  `config.set_max_calls` exists so a client can state its expectation;
  anything above 1 is refused with `not_implemented`
- Presence (buddy list, subscribe/notify) — instant messaging (SIP
  MESSAGE) is in scope, presence is not
- In-dialog typing indications (during an active call) — out-of-dialog
  `im.typing`/`typing` are in scope, see `pjsua_call_send_typing_ind`'s
  note under the `typing` event
- Multiple concurrent control connections
- Transport-layer authentication/encryption on the control socket itself
  (rely on filesystem/loopback trust boundary)

## Open questions

- [x] Incoming-call ring timeout: should the daemon apply a default
      (e.g. auto-reject after N seconds) or is an unbounded ring
      acceptable given a single always-connected controller? — resolved:
      no fixed default; made an explicit runtime choice instead via
      `config.set_ring_timeout`/`config.get_ring_timeout` (0 = disabled,
      unbounded ring, matching the original v1 behavior). See the
      `incoming_call` event and `call.hangup`'s note on rejection codes
      — the auto-reject uses `480 Temporarily Unavailable`.
- [x] `call.answer` video default when the client doesn't specify
      `video`: resolved — mirrors the incoming offer (see the
      `call.answer` section above), not a fixed audio-only default.
- [ ] Does the control socket need any authentication beyond filesystem
      permissions, given the target threat model? Revisit before exposing
      the TCP transport option outside development builds.
- [x] Reconnect behavior: if the controlling client drops mid-call, does
      the call continue and simply become uncontrollable until a client
      reconnects (current assumption), or should the daemon hang up
      calls when the control connection is lost? — resolved: the call
      continues; see [Robustness](#robustness) ("Client disconnect").
