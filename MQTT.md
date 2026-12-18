# MQTT API

MQTT is optional and configured through the web UI, HTTP API, or MQTT RPC API.
The default topic prefix is `irhub`; every topic below uses `<prefix>` as a
placeholder. MQTT uses QoS 0. Only the online/offline topic is retained.

The firmware accepts packets up to `MQTT_BUFFER_SIZE` (32 KiB by default). Broker
and client limits must also be large enough for raw captures, imports, or exports.

## Connection status

| Topic | Direction | Retained | Payload |
|---|---|---:|---|
| `<prefix>/status` | Device publishes | Yes | `online` or last-will `offline` |

The MQTT client ID is the unique device hostname, such as `irhub-4EF5A0`.

## Direct control topics

These topics provide compact control and remain backward compatible.

| Topic | Direction | Payload |
|---|---|---|
| `<prefix>/ch/<1-4>/send` | Device subscribes | Stored command name or send JSON |
| `<prefix>/learn` | Device subscribes | Name for the command to learn |
| `<prefix>/learn/cancel` | Device subscribes | Any payload |
| `<prefix>/event` | Device publishes | JSON send result |
| `<prefix>/learn/status` | Device publishes | Learning state string |
| `<prefix>/learned` | Device publishes | JSON learned-command result |

Publish a named command:

```text
Topic:   irhub/ch/1/send
Payload: XF_CH_UP
```

Named command with options:

```json
{"cmd":"XF_CH_UP","repeat":1,"hz":38}
```

Ad-hoc decoded or raw commands:

```json
{"proto":"NEC","bits":32,"hex":"20DF10EF","repeat":0}
```

```json
{"raw":[9000,4500,560,560],"hz":38,"repeat":0}
```

The channel is taken from the topic. Send results are published to
`<prefix>/event`:

```json
{"event":"sent","ch":1,"cmd":"XF_CH_UP","ok":true}
```

Errors include an `error` field. Learning publishes `waiting`, `learned`,
`timeout`, `cancelled`, or `save_failed` to `<prefix>/learn/status`. A successful
capture also publishes:

```json
{"name":"TV_POWER","summary":"NEC 32b 0x20DF10EF"}
```

## Request/response API

The request/response API provides full management control and explicit results.

| Topic | Direction |
|---|---|
| `<prefix>/api/request` | Device subscribes |
| `<prefix>/api/response` | Device publishes |

Request format:

```json
{"id":"request-123","action":"status.get","params":{}}
```

Success response:

```json
{"id":"request-123","action":"status.get","ok":true,"data":{}}
```

Error response:

```json
{"id":"request-123","action":"send","ok":false,"error":"unknown command: TEST"}
```

`id` is echoed unchanged and should be unique per requesting client. Responses
are not retained. Malformed JSON produces `{"ok":false,"error":"bad json"}`
without a correlation ID.

### Actions

| Action | `params` | Successful `data` / effect |
|---|---|---|
| `status.get` | `{}` | Same fields as HTTP `GET /api/status` |
| `send` | Send object | Sends named, decoded, raw, or sequence IR |
| `learn.get` | `{}` | `{active,state,name}` |
| `learn.start` | `{"name":"TV_POWER"}` | Starts learning |
| `learn.cancel` | `{}` | Cancels active learning |
| `commands.list` | `{}` | Merged command summaries and built-in flags |
| `commands.export` | `{}` | `{commands:{...}}` containing learned commands |
| `commands.import` | `{"commands":{...}}` | `{imported:N}` |
| `command.delete` | `{"name":"TV_POWER"}` | Deletes learned command |
| `config.get` | `{}` | Non-secret configuration |
| `channels.get` | `{}` | `{channels:[{id,alias},...]}` |
| `channels.set` | `{channels:[{id,alias},...]}` | Saves aliases without rebooting |
| `config.set` | Configuration fields | Saves settings, responds, then reboots |
| `reboot` | `{}` | Responds, then reboots |

The `send` parameter shapes and command formats are identical to `POST
/api/send`; see [API.md](API.md#sending-ir). Sequence commands are sent once and
ignore `repeat`.

`commands.import` expects the same name-to-command object documented for HTTP
import. Imports merge into learned commands and replace matching names. Export
contains learned commands only, not built-in presets.

`config.set` accepts the same optional fields as HTTP configuration. Passwords
are not returned by `config.get`; blank password and prefix values preserve the
stored values. The response is published on the old prefix before reboot, even
when the request changes `mqttPrefix`.

`channels.set` requires all four unique channel IDs. Aliases are trimmed, limited
to 40 UTF-8 bytes, and blank values reset to `Channel N`. Numeric channel IDs
remain the stable values used by send requests. Alias changes apply immediately.

### mosquitto examples

Subscribe to API responses and events:

```sh
mosquitto_sub -h 192.168.1.10 -t 'irhub/api/response' -t 'irhub/event' -v
```

Query status:

```sh
mosquitto_pub -h 192.168.1.10 -t 'irhub/api/request' \
  -m '{"id":"1","action":"status.get","params":{}}'
```

Send a command with an explicit response:

```sh
mosquitto_pub -h 192.168.1.10 -t 'irhub/api/request' \
  -m '{"id":"2","action":"send","params":{"ch":1,"cmd":"XF_CH_UP"}}'
```

Delete a learned command:

```sh
mosquitto_pub -h 192.168.1.10 -t 'irhub/api/request' \
  -m '{"id":"3","action":"command.delete","params":{"name":"TV_POWER"}}'
```

## Security and delivery

The firmware supports broker username/password authentication but does not use
TLS. QoS 0 does not guarantee delivery. Use unique request IDs, application-level
timeouts, and retries where required. Keep the broker on a trusted network.

For the built-in Comcast/Xfinity command set, see [XFINITY.md](XFINITY.md).