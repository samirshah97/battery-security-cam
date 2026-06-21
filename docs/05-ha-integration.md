# 05 — Home Assistant integration

Targets the live [home-server](https://github.com/samirshah97/home-server) stack: Docker HA + Mosquitto on Ubuntu (`192.168.0.45` LAN).

## Integration model

| Layer | Role |
|-------|------|
| **MQTT discovery** | Auto-create entities (camera, binary_sensors, switch, button, battery) |
| **Mobile app notify** | Snapshot in push notification |
| **Generic / MQTT camera** | Live view during wake window only |
| **Frigate (optional)** | Record **during wake burst** — not 24/7 |

No Frigate required for v1.

## Entity map (doorbell example)

| HA entity | Purpose |
|-----------|---------|
| `binary_sensor.front_door_doorbell_button` | Button press |
| `binary_sensor.front_door_doorbell_motion` | PIR event pulse |
| `camera.front_door_doorbell_main` | Snapshot + live when online |
| `sensor.front_door_doorbell_battery` | Charge level |
| `switch.front_door_doorbell_motion_armed` | Enable/disable PIR wake |
| `button.front_door_doorbell_wake` | Force wake + 90 s stream |

Entity IDs vary by discovery; adjust automations after first provision.

## Example package

See [`ha-config/packages/battery-security-cam.yaml`](../ha-config/packages/battery-security-cam.yaml).

Copy into your HA config `packages/` and replace entity IDs after devices appear.

## Automations

### Doorbell pressed (high priority)

```yaml
alias: "Doorbell: visitor"
trigger:
  - platform: state
    entity_id: binary_sensor.front_door_doorbell_button
    to: "on"
action:
  - service: notify.mobile_app_<your_phone>
    data:
      title: "Doorbell"
      message: "Someone at the front door"
      data:
        image: "{{ states('camera.front_door_doorbell_main') }}"
```

Use `camera.snapshot` service if MQTT image topic needs explicit pull:

```yaml
  - service: camera.snapshot
    target:
      entity_id: camera.front_door_doorbell_main
    data:
      filename: "/config/www/snapshots/doorbell_last.jpg"
```

### Motion at door (lower priority)

```yaml
alias: "Doorbell: motion"
trigger:
  - platform: state
    entity_id: binary_sensor.front_door_doorbell_motion
    to: "on"
condition:
  - condition: state
    entity_id: switch.front_door_doorbell_motion_armed
    state: "on"
action:
  - service: notify.mobile_app_<your_phone>
    data:
      title: "Front door motion"
      message: "Motion detected"
      data:
        image: "{{ states('camera.front_door_doorbell_main') }}"
```

### Disable PIR at night (optional)

```yaml
alias: "Doorbell: disable PIR overnight"
trigger:
  - platform: time
    at: "23:00:00"
action:
  - service: switch.turn_off
    target:
      entity_id: switch.front_door_doorbell_motion_armed
```

### Low battery warning

```yaml
alias: "Doorbell: low battery"
trigger:
  - platform: numeric_state
    entity_id: sensor.front_door_doorbell_battery
    below: 20
action:
  - service: notify.mobile_app_<your_phone>
    data:
      title: "Doorbell battery low"
      message: "Charge the front door doorbell soon"
```

### Nightlight tie-in (future)

When nightlight MQTT nodes exist:

```yaml
alias: "Motion: porch nightlight boost"
trigger:
  - platform: state
    entity_id: binary_sensor.front_door_doorbell_motion
    to: "on"
condition:
  - condition: sun
    after: sunset
action:
  - service: light.turn_on
    target:
      entity_id: light.hallway_nightlight_rgb
    data:
      brightness: 80
```

## Live view from HA app

1. User opens camera entity or presses **Wake** button  
2. HA publishes `{"wake": true, "stream": true, "durationSec": 90}` to `/set`  
3. Device wakes, publishes `online`, starts H.264 URL in `/attributes`  
4. HA camera card plays stream until device sleeps (~90 s)

Optional: run **go2rtc** on home-server to restream RTSP → WebRTC for smoother Tailscale viewing.

## Optional Frigate (event burst)

Trigger Frigate recording only while device is awake:

```yaml
alias: "Frigate: record doorbell event"
trigger:
  - platform: state
    entity_id: binary_sensor.front_door_doorbell_button
    to: "on"
action:
  - service: mqtt.publish
    data:
      topic: frigate/front_door/recordings/set
      payload: "ON"
  - delay: "00:01:30"
  - service: mqtt.publish
    data:
      topic: frigate/front_door/recordings/set
      payload: "OFF"
```

Frigate config (when device supports RTSP during wake):

```yaml
cameras:
  front_door:
    ffmpeg:
      inputs:
        - path: rtsp://192.168.0.50:8554/h264
          roles: [record, detect]
    detect:
      enabled: true
      width: 1280
      height: 720
      fps: 5
    record:
      enabled: true
      retain:
        days: 7
        mode: motion
```

Person filtering runs on **NUC** during the burst — zero extra device battery.

## Remote access

- **Do not** port-forward camera or MQTT  
- View via **Tailscale → HA** ([smart-home network doc](https://github.com/samirshah97/smart-home/blob/main/docs/02-network-remote-access.md))  
- Devices stay LAN-only

## Privacy

- All video processing local (HA + optional Frigate on home-server)  
- Define retention on snapshots/clips  
- Be mindful of audio laws if adding mic in v2
