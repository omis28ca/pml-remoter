# Comcast/Xfinity IR support

The firmware includes built-in commands for Comcast/Xfinity set-top boxes that
use XR2/XR11-era XMP IR signaling. They can be sent immediately without first
learning a remote.

The presets were transcribed from captures published by
[MrJimmo/ComcastVizioRemote](https://github.com/MrJimmo/ComcastVizioRemote).
The firmware builds and has been flashed successfully, but the preset set has not
yet been verified against a physical Xfinity box. Xfinity hardware and regional
firmware can vary; the learning override workflow below handles incompatible
buttons without changing the firmware.

## Quick start

1. Connect a transistor-driven IR emitter to one of the four output channels.
2. Aim or attach that emitter to the Xfinity box's IR receiver window.
3. Open the web UI at the device's `http://irhub-XXXXXX.local` address.
4. Find an `XF_*` command and press the alias for the wired output channel.

Set a descriptive alias such as `Living Room Xfinity` under **Output channels**
in the web UI. The alias is stored on the hub; API and MQTT sends continue using
the stable numeric channel ID.

For example, send channel-up through output channel 1:

```sh
curl 'http://irhub-XXXXXX.local/send?ch=1&cmd=XF_CH_UP&repeat=0'
```

The matching status pixel lights while the IR transmission is active.

## Box command inventory

The inventory contains 39 box-side presets. Except for the sequences noted later,
all box commands are single 64-bit XMP codes.

| Group | Commands | Function |
|---|---|---|
| Power | `XF_POWER` | Box power toggle |
| Combined power | `XF_ALL_POWER` | TV and box power sequence |
| Channels | `XF_CH_UP`, `XF_CH_DOWN` | Channel up/down |
| Numbers | `XF_NUM_0`, `XF_NUM_1`, `XF_NUM_2`, `XF_NUM_3`, `XF_NUM_4`, `XF_NUM_5`, `XF_NUM_6`, `XF_NUM_7`, `XF_NUM_8`, `XF_NUM_9` | Numeric keypad |
| Navigation | `XF_UP`, `XF_DOWN`, `XF_LEFT`, `XF_RIGHT`, `XF_OK` | Navigation and selection |
| Navigation | `XF_EXIT`, `XF_LAST` | Exit and last channel |
| Guide/menu | `XF_GUIDE`, `XF_MENU`, `XF_INFO` | Guide, Xfinity menu, and information |
| Pages/favorites | `XF_PAGE_UP`, `XF_PAGE_DOWN`, `XF_FAV` | Paging and favorites |
| DVR transport | `XF_REWIND`, `XF_PLAY`, `XF_PAUSE`, `XF_FF`, `XF_STOP`, `XF_REC` | Playback and recording |
| Other | `XF_SEARCH`, `XF_SWAP` | Search and tuner swap |
| Color keys | `XF_A`, `XF_B`, `XF_C`, `XF_D` | A/B/C/D function keys |

There are no box-side volume or mute command names. The physical Xfinity remote
sends volume and mute to the paired TV or AVR; its box-side XMP frame is a no-op
and is not useful as a preset.

## Paired-TV commands

These five 32-bit NEC presets reproduce TV codes emitted by the captured XR2
remote:

| Command | Function |
|---|---|
| `XF_TV_POWER` | TV power toggle |
| `XF_TV_INPUT` | TV input |
| `XF_TV_VOL_UP` | TV volume up |
| `XF_TV_VOL_DOWN` | TV volume down |
| `XF_TV_MUTE` | TV mute |

They were captured against a Vizio configured with remote code 11758. Similar
codes are reused by many cable-compatible TVs, but they are not universal. Learn
your actual TV remote under the same command names if these defaults do not work.

## Multi-code buttons

Three presets are fixed sequences. They run once in order, and `repeat` is
ignored.

| Command | Sequence |
|---|---|
| `XF_ALL_POWER` | TV NEC power, 150 ms delay, box XMP power, 500 ms delay, final XMP frame |
| `XF_GUIDE` | Guide XMP frame, 500 ms delay, final XMP frame |
| `XF_MENU` | Menu XMP frame, 500 ms delay, final XMP frame |

The 500 ms delays come from the source capture. The 150 ms TV-to-box delay in
`XF_ALL_POWER` is a protocol-switch safety interval and may need tuning if a
particular setup handles combined power unreliably.

## HTTP control

Named send with JSON:

```sh
curl -X POST -H 'Content-Type: application/json' \
  -d '{"ch":1,"cmd":"XF_GUIDE","repeat":0}' \
  http://irhub-XXXXXX.local/api/send
```

Simple GET for control systems:

```text
GET /send?ch=2&cmd=XF_NUM_5&repeat=0
```

List all commands and identify built-ins or learned overrides:

```sh
curl http://irhub-XXXXXX.local/api/commands
```

See [API.md](API.md) for all routes and response formats.

## MQTT control

Direct command using the default `irhub` prefix:

```text
Topic:   irhub/ch/1/send
Payload: XF_CH_UP
```

Direct command with options:

```json
{"cmd":"XF_CH_UP","repeat":1}
```

Correlated request/response command, published to `irhub/api/request`:

```json
{"id":"xfinity-1","action":"send","params":{"ch":1,"cmd":"XF_CH_UP","repeat":0}}
```

The result is published to `irhub/api/response`, and every send also produces an
event on `irhub/event`. Replace `irhub` when a different MQTT prefix is configured.
See [MQTT.md](MQTT.md) for all topics and management actions.

## TCP control

Connect to port 4999 and send one command per line:

```text
SEND 1 XF_CH_UP 0
SEND 2 XF_GUIDE 0
```

Responses are `OK` or `ERR <description>`.

## Learning an override

Learned commands take priority over built-in presets with the same name. This
lets a different box generation replace only the buttons that do not match.

Using HTTP:

1. Start learning with `POST /api/learn` and body `{"name":"XF_CH_UP"}`.
2. Point the original remote at the receiver and press Channel Up.
3. Poll `GET /api/learn` until the state is `learned`.
4. Future sends of `XF_CH_UP` use the learned version.

Using MQTT RPC, publish:

```json
{"id":"learn-1","action":"learn.start","params":{"name":"XF_CH_UP"}}
```

To remove the override and reveal the built-in again:

```text
POST /api/delete?name=XF_CH_UP
```

or publish:

```json
{"id":"delete-1","action":"command.delete","params":{"name":"XF_CH_UP"}}
```

Exports contain learned commands only. Built-in Xfinity presets remain compiled
into the firmware and cannot be permanently deleted.

## Troubleshooting

- Confirm the selected output channel matches the emitter wiring; its status
  pixel should light during transmission.
- Aim the emitter directly at the box receiver window. For a stick-on emitter,
  reduce LED current if close placement causes unreliable reception.
- Do not drive an IR LED directly from an ESP32 GPIO. Use the transistor circuit
  in [README.md](README.md#wiring-classic-esp32-devkit-pins-are-in-includeconfigh).
- Sending is intentionally rejected while learning is active.
- Try a small repeat count for single-code buttons. Repeat is ignored for
  `XF_ALL_POWER`, `XF_GUIDE`, and `XF_MENU`.
- If only some buttons fail, learn those exact `XF_*` names as overrides.
- If every preset fails, verify emitter polarity/current and confirm the box can
  receive IR rather than requiring a paired RF-only remote path.