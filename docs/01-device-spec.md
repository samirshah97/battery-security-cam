# 01 — Device specification

Shared platform for **doorbell** and **camera** SKUs. One firmware tree; `device_type` in NVS (`doorbell` | `camera`).

## Compute module (prototype)

| Part | Example | Notes |
|------|---------|-------|
| SoC module | **ESP32-P4-WIFI6** (Waveshare / DFRobot FireBeetle 2) | P4: MIPI-CSI, H.264 1080p30, ISP; C6: Wi-Fi 6, BLE 5 |
| Camera | **OV5647** 5MP MIPI (RPi Camera Module B class) | 1080p60 / 640×480@90; FFC cable |
| Motion (both SKUs) | **AM312** mini PIR | ~15 µA; RTC GPIO wake — see [02-motion-detection.md](02-motion-detection.md) |
| Doorbell only | Momentary button | Membrane on front panel → RTC GPIO wake |
| Battery | 1× **18650** (3000 mAh) doorbell; 2× optional for camera | Protected cell + holder |
| Charge | **TP4056** or IP5306 + USB-C | Load-sharing so charge works while idle |
| Power gating | **Load switch** on camera 3.3 V rail | Mandatory — sensor draws mA even when SoC sleeps |
| C6 shutdown | GPIO hold **C6 reset/enable** low in sleep | Dev boards leak ~33 mA if C6 stays on |

Production v2 may add a dedicated **ESP32-C3 supervisor** (power-gate entire P4 block). Prototype uses integrated P4-WIFI6 module.

## Wiring (prototype bench)

```
18650 (+) ──► protection ──► TP4056 ──► 5V rail
                              │
                    ESP32-P4-WIFI6 (5V in)
                              │
         Load switch ──► OV5647 camera (3.3V)
         AM312 OUT ──► RTC GPIO (e.g. GPIO13 class pin — verify on module)
         Button ──► RTC GPIO (doorbell SKU only)
         Battery divider ──► ADC (battery %)
```

> Pin assignments must be validated against the specific module schematic before PCB layout.

## SKU differences

| Feature | Doorbell | Camera |
|---------|----------|--------|
| Button | Yes | No |
| PIR default | **On** | **Off** (configurable) |
| Enclosure | Wall plate, 15° lens wedge, button membrane | Bracket / corner mount |
| Typical battery | 1× 18650 | 1–2× 18650 |
| BLE advertised name | `ESP32 Doorbell Setup` | `ESP32 Camera Setup` |

## Wake sources

| Source | Doorbell | Camera | Priority |
|--------|----------|--------|----------|
| Button press | Yes | — | Highest (visitor) |
| PIR motion | Yes (default on) | Optional | Medium |
| MQTT `/set` `{ "wake": true }` | Yes | Yes | On-demand live view |
| HA `button.wake` entity | Yes | Yes | Same as MQTT |

## Active sequence (wake state machine)

```mermaid
stateDiagram-v2
    [*] --> DeepSleep
    DeepSleep --> Boot: button / PIR / MQTT wake
    Boot --> WiFiConnect: enable rails
    WiFiConnect --> Capture: MQTT online
    Capture --> Publish: JPEG burst + optional H.264
    Publish --> StreamOptional: if live view requested
    StreamOptional --> Cooldown: max 60–90 s
    Cooldown --> DeepSleep: disable rails
```

### Timing targets

| Phase | Target |
|-------|--------|
| Wake → Wi-Fi connected | < 3 s |
| Wake → first JPEG | < 4 s |
| H.264 stream window (if requested) | 60–90 s max |
| PIR cooldown after event | 30–60 s (ignore PIR) |
| Total awake (button, no live view) | 5–15 s |

### Event types (MQTT `state` JSON)

```json
{
  "event": "doorbell",
  "trigger": "button",
  "timestamp": "2026-06-21T02:00:00Z"
}
```

```json
{
  "event": "motion",
  "trigger": "pir",
  "timestamp": "2026-06-21T02:05:00Z"
}
```

```json
{
  "event": "wake",
  "trigger": "mqtt",
  "timestamp": "2026-06-21T02:10:00Z"
}
```

## Video modes

| Mode | When | Format |
|------|------|--------|
| Snapshot burst | Every wake | 3× JPEG (~200 KB each) on snapshot topic |
| Live stream | MQTT `stream: true` or HA live view | H.264 1080p, HTTP or RTSP, **60–90 s max** |
| Continuous stream | — | **Not supported** on battery |

## Firmware modules (future)

- `node_id` from C6 or P4 MAC → `doorbell-a1b2c3` / `camera-a1b2c3`
- MQTT: LWT, discovery, idempotent `/set`
- BLE: extended GATT per smart-home `05-device-provisioning.md`
- PIR: debounce + cooldown in firmware
- Power: camera load switch + C6 enable sequence before `esp_deep_sleep_start()`

## Enclosure notes

- **PIR placement:** beside lens, not behind diffuser; shield from direct sun / HVAC
- **Wi-Fi antenna:** keep away from PIR (false triggers from RF heating — see community notes on PIR + ESP antenna)
- **Ventilation:** small slots; TP4056/charger heat in sealed box
- **USB-C:** bottom access for charging without full removal

## Non-goals (this device)

- Two-way audio (v2 possible with P4 I2S + MEMS mic)
- Package / person AI on-device (run on NUC during event window if desired)
- IR night vision (OV5647 has no IR — v2 sensor swap)
- Wired PoE variant (different product)
