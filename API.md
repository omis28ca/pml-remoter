# HTTP API

The ESP32 IR Hub exposes an unauthenticated HTTP API on port 80. Use the device's
mDNS name, such as `http://irhub-4EF5A0.local`, or its IP address.

JSON requests should use `Content-Type: application/json`. Successful mutations
return `{"ok":true}` unless documented otherwise. Errors return:

```json
{"ok":false,"error":"description"}
```

## Device status

### `GET /api/status`

Returns current device and connection state.

```json
{
  "ip": "192.168.1.50",
  "hostname": "irhub-4EF5A0",
  "url": "http://irhub-4EF5A0.local",
  "ap": false,
  "rssi": -55,
  "channels": 4,
  "channelAliases": ["Living Room Xfinity","Bedroom TV","AV Receiver","Projector"],
  "mqtt": "connected",
  "learn": "idle",
  "tcpPort": 4999,
  "uptime": 120,
  "heap": 201432
}
```

`mqtt` is `off`, `connected`, or `disconnected`. In setup AP mode, `ap` is true,
`ip` is the AP address, and `rssi` is zero.

## Sending IR

### `POST /api/send`

Send a stored or built-in command:

```json
{"ch":1,"cmd":"XF_CH_UP","repeat":0}
```

Send a decoded protocol value:

```json
{"ch":2,"proto":"NEC","bits":32,"hex":"20DF10EF","repeat":1}
```

Send raw pulse durations in microseconds:

```json
{"ch":3,"raw":[9000,4500,560,560],"hz":38,"repeat":0}
```

Send a sequence once, with optional delays between codes:

```json
{
  "ch":4,
  "seq":[
    {"proto":"NEC","bits":32,"hex":"20DF10EF"},
    {"delayMs":500},
    {"proto":"NEC","bits":32,"hex":"20DF40BF"}
  ]
}
```

Channels are 1-4. `repeat` defaults to zero and is clamped to 0-20. Sequence
commands ignore `repeat`. `hz` defaults to 38 kHz for raw data. When `cmd` names
a stored raw command, top-level `hz` temporarily overrides its carrier frequency.
Sending is rejected while learning is active.

Returns `200` on success or `400` for malformed JSON, invalid channels, unknown
commands, unsupported protocols, or a busy learner.

### `GET /send`

Simplified named-command endpoint for control systems:

```text
GET /send?ch=1&cmd=XF_CH_UP&repeat=0&hz=38
```

`ch` and `cmd` are required. `repeat` and raw-command `hz` override are optional.
The response is the same as `POST /api/send`.

## Commands

### `GET /api/commands`

Returns learned and built-in commands keyed by name:

```json
{
  "XF_CH_UP":{"summary":"XMP 64b 0x...","builtin":true},
  "POWER":{"summary":"NEC 32b 0x20DF10EF","builtin":false,"overridden":false}
}
```

`overridden:true` means a learned command currently shadows a built-in command
with the same name.

### `POST /api/delete?name=POWER`

Deletes a learned command. Deleting a learned override reveals its built-in
version again. Returns `400` if `name` is missing and `500` if persistence fails.

### `GET /api/export`

Downloads `irhub-commands.json`, containing learned commands only. Built-in
presets are not included.

### `POST /api/import`

The body is an object mapping command names to command definitions:

```json
{
  "POWER":{"proto":"NEC","bits":32,"hex":"20DF10EF","hz":38},
  "RAW_TEST":{"raw":[9000,4500,560,560],"hz":38}
}
```

Returns `{"ok":true,"imported":2}`. Names are sanitized and limited to 40
characters. Existing names are replaced. Returns `400` for a non-object body and
`500` if persistence fails.

## Learning

### `POST /api/learn`

```json
{"name":"TV_POWER"}
```

Starts a 15-second learning window. Returns `400` if the name is missing and
`409` if learning is already active.

### `GET /api/learn`

```json
{"active":true,"state":"waiting","name":"TV_POWER"}
```

States include `idle`, `waiting`, `learned`, `timeout`, `cancelled`, and
`save_failed`.

### `POST /api/learn/cancel`

Cancels an active learning operation. The operation is idempotent.

## Channel aliases

Channel IDs remain the stable values used for sending. Aliases are persistent
display labels for control interfaces and can be changed without rebooting.

### `GET /api/channels`

```json
{
  "channels":[
    {"id":1,"alias":"Living Room Xfinity"},
    {"id":2,"alias":"Bedroom TV"},
    {"id":3,"alias":"AV Receiver"},
    {"id":4,"alias":"Projector"}
  ]
}
```

### `POST /api/channels`

Send all four channel objects using unique IDs 1-4 and string aliases:

```json
{
  "channels":[
    {"id":1,"alias":"Living Room Xfinity"},
    {"id":2,"alias":"Bedroom TV"},
    {"id":3,"alias":"AV Receiver"},
    {"id":4,"alias":"Projector"}
  ]
}
```

Aliases are trimmed and limited to 40 UTF-8 bytes. A blank alias resets that
entry to `Channel N`. A successful response contains `ok:true` plus the normalized
channel array. Returns `400` for invalid input and `500` if persistence fails.
Changes take effect immediately without a reboot.

## Configuration

### `GET /api/config`

Returns non-secret configuration:

```json
{
  "ssid":"ExampleWiFi",
  "mqttEnabled":true,
  "mqttHost":"192.168.1.10",
  "mqttPort":1883,
  "mqttUser":"irhub",
  "mqttPrefix":"irhub"
}
```

Wi-Fi and MQTT passwords are never returned.

### `POST /api/config`

All fields are optional:

```json
{
  "ssid":"ExampleWiFi",
  "pass":"wifi-password",
  "mqttEnabled":true,
  "mqttHost":"192.168.1.10",
  "mqttPort":1883,
  "mqttUser":"irhub",
  "mqttPass":"mqtt-password",
  "mqttPrefix":"irhub"
}
```

Blank `pass`, `mqttPass`, or `mqttPrefix` values preserve the existing value.
After a successful save, the device reboots in approximately one second. Returns
`400` for malformed JSON and `500` if persistence fails.

## Reboot

### `POST /api/reboot`

Returns `{"ok":true}` and reboots the device after approximately 500 ms.

## curl examples

```sh
curl http://irhub-4EF5A0.local/api/status
curl -X POST -H "Content-Type: application/json" \
  -d '{"ch":1,"cmd":"XF_CH_UP"}' \
  http://irhub-4EF5A0.local/api/send
curl -X POST -H "Content-Type: application/json" \
  -d '{"name":"TV_POWER"}' \
  http://irhub-4EF5A0.local/api/learn
```

## Security

The HTTP API has no authentication or TLS. Run it only on a trusted network or
place it behind an authenticated gateway.

For the built-in Comcast/Xfinity command set, see [XFINITY.md](XFINITY.md).