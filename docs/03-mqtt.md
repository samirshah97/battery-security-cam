# 03 — MQTT contract

Follows the parent [smart-home MQTT conventions](https://github.com/samirshah97/smart-home/blob/main/docs/04-mqtt-conventions.md). This doc adds device-specific topics and discovery payloads.

## Identifiers

| Concept | Doorbell example | Camera example |
|---------|------------------|----------------|
| `device_type` | `doorbell` | `camera` |
| `node_id` | `doorbell-a1b2c3` | `camera-d4e5f6` |
| `area` | `frontdoor` | `garage` |
| Base topic | `home/frontdoor/doorbell-a1b2c3` | `home/garage/camera-d4e5f6` |

`node_id` = `<device_type>-<shortMac>` derived at first boot; stable across reprovision.

## Topic schema

Under `home/<area>/<node_id>/`:

| Suffix | Direction | Retain | Purpose |
|--------|-----------|--------|---------|
| `/availability` | device → HA | yes | `online` / `offline` (LWT) |
| `/state` | device → HA | yes | JSON status + last event |
| `/set` | HA → device | no | Commands (wake, stream, config) |
| `/snapshot` | device → HA | no* | JPEG binary or base64 (*retain last optional) |
| `/motion/state` | device → HA | yes | `ON` / `OFF` for PIR event pulse |
| `/doorbell/state` | device → HA | yes | doorbell SKU only; `ON` / `OFF` |

> **Connect-on-wake:** device publishes `online` at wake start and `offline` before sleep. Between events the entity is **unavailable** — expected for battery devices.

## State JSON (`/state`, retained)

```json
{
  "event": "motion",
  "trigger": "pir",
  "motionArmed": true,
  "streamActive": false,
  "batteryPct": 78,
  "firmwareVersion": "0.1.0",
  "timestamp": "2026-06-21T02:05:00Z"
}
```

| Field | Values |
|-------|--------|
| `event` | `idle` \| `doorbell` \| `motion` \| `wake` |
| `trigger` | `button` \| `pir` \| `mqtt` \| `none` |
| `motionArmed` | bool |
| `streamActive` | bool |
| `batteryPct` | 0–100 |

## Command JSON (`/set`)

```json
{ "wake": true, "stream": true, "durationSec": 90 }
```

```json
{ "motionArmed": false }
```

```json
{ "pirCooldownSec": 60 }
```

Commands must be **idempotent**. Device applies and echoes updated `/state`.

## Discovery payloads

Discovery prefix: `homeassistant/<component>/<node_id>/<object_id>/config`

### Doorbell button — `binary_sensor`

Topic: `homeassistant/binary_sensor/doorbell-a1b2c3/button/config`

```json
{
  "name": "Doorbell",
  "unique_id": "doorbell-a1b2c3-button",
  "state_topic": "home/frontdoor/doorbell-a1b2c3/doorbell/state",
  "payload_on": "ON",
  "payload_off": "OFF",
  "device_class": "occupancy",
  "availability_topic": "home/frontdoor/doorbell-a1b2c3/availability",
  "payload_available": "online",
  "payload_not_available": "offline",
  "qos": 1,
  "device": {
    "identifiers": ["doorbell-a1b2c3"],
    "name": "Front Door Doorbell",
    "manufacturer": "DIY",
    "model": "Battery Doorbell v1",
    "sw_version": "0.1.0"
  }
}
```

### Motion — `binary_sensor`

Topic: `homeassistant/binary_sensor/doorbell-a1b2c3/motion/config`

```json
{
  "name": "Motion",
  "unique_id": "doorbell-a1b2c3-motion",
  "state_topic": "home/frontdoor/doorbell-a1b2c3/motion/state",
  "payload_on": "ON",
  "payload_off": "OFF",
  "device_class": "motion",
  "availability_topic": "home/frontdoor/doorbell-a1b2c3/availability",
  "payload_available": "online",
  "payload_not_available": "offline",
  "qos": 1,
  "device": {
    "identifiers": ["doorbell-a1b2c3"],
    "name": "Front Door Doorbell"
  }
}
```

### Camera — `camera`

Topic: `homeassistant/camera/doorbell-a1b2c3/main/config`

```json
{
  "name": null,
  "unique_id": "doorbell-a1b2c3-main",
  "topic": "home/frontdoor/doorbell-a1b2c3/snapshot",
  "availability_topic": "home/frontdoor/doorbell-a1b2c3/availability",
  "payload_available": "online",
  "payload_not_available": "offline",
  "qos": 1,
  "device": {
    "identifiers": ["doorbell-a1b2c3"],
    "name": "Front Door Doorbell"
  }
}
```

For live view while awake, publish `stream_url` via MQTT camera JSON schema or document HTTP URL in `/attributes`:

```json
{
  "stream_url": "http://192.168.0.50:8080/h264",
  "still_url": "http://192.168.0.50:8080/snapshot.jpg"
}
```

### Battery — `sensor`

Topic: `homeassistant/sensor/doorbell-a1b2c3/battery/config`

```json
{
  "name": "Battery",
  "unique_id": "doorbell-a1b2c3-battery",
  "state_topic": "home/frontdoor/doorbell-a1b2c3/state",
  "value_template": "{{ value_json.batteryPct }}",
  "unit_of_measurement": "%",
  "device_class": "battery",
  "state_class": "measurement",
  "availability_topic": "home/frontdoor/doorbell-a1b2c3/availability",
  "qos": 1,
  "device": {
    "identifiers": ["doorbell-a1b2c3"],
    "name": "Front Door Doorbell"
  }
}
```

### Motion armed — `switch`

Topic: `homeassistant/switch/doorbell-a1b2c3/motion_armed/config`

```json
{
  "name": "Motion armed",
  "unique_id": "doorbell-a1b2c3-motion-armed",
  "state_topic": "home/frontdoor/doorbell-a1b2c3/state",
  "value_template": "{{ 'ON' if value_json.motionArmed else 'OFF' }}",
  "command_topic": "home/frontdoor/doorbell-a1b2c3/set",
  "payload_on": "{\"motionArmed\": true}",
  "payload_off": "{\"motionArmed\": false}",
  "availability_topic": "home/frontdoor/doorbell-a1b2c3/availability",
  "qos": 1,
  "device": {
    "identifiers": ["doorbell-a1b2c3"],
    "name": "Front Door Doorbell"
  }
}
```

### Wake / live view — `button`

Topic: `homeassistant/button/doorbell-a1b2c3/wake/config`

```json
{
  "name": "Wake",
  "unique_id": "doorbell-a1b2c3-wake",
  "command_topic": "home/frontdoor/doorbell-a1b2c3/set",
  "payload_press": "{\"wake\": true, \"stream\": true, \"durationSec\": 90}",
  "availability_topic": "home/frontdoor/doorbell-a1b2c3/availability",
  "qos": 1,
  "device": {
    "identifiers": ["doorbell-a1b2c3"],
    "name": "Front Door Doorbell"
  }
}
```

## Mosquitto ACL (per device)

```
user doorbell-a1b2c3
topic readwrite home/frontdoor/doorbell-a1b2c3/#
topic write homeassistant/+/doorbell-a1b2c3/#
```

## Capabilities topic (optional)

Retained `home/<area>/<node_id>/capabilities`:

```json
{
  "apiVersion": 1,
  "firmwareVersion": "0.1.0",
  "deviceType": "doorbell",
  "features": {
    "pir": true,
    "button": true,
    "h264Stream": true,
    "maxStreamSec": 90
  }
}
```

## Firmware checklist

- [ ] Stable `node_id` from MAC
- [ ] Per-device MQTT credentials + ACL
- [ ] LWT `offline` on `/availability`
- [ ] Retained discovery on connect
- [ ] Idempotent `/set` handler
- [ ] Publish `offline` before deep sleep
- [ ] PIR cooldown enforced in firmware
