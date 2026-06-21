# 06 — Build order

Phased plan from bench prototype to installed SKUs. **Documentation and spikes first** — firmware directories added when R1 starts.

```mermaid
flowchart LR
    R1[R1 Power spike] --> R2[R2 Video spike]
    R2 --> R3[R3 MQTT spike]
    R3 --> R4[R4 Doorbell SKU]
    R4 --> R5[R5 Camera SKU]
    R5 --> R6[R6 BLE prov]
    R6 --> R7[R7 Carrier PCB]
```

## R1 — Power spike

**Goal:** Measure real sleep and wake mAh on dev kit + load switch hack.

| Task | Done when |
|------|-----------|
| Order ESP32-P4-WIFI6 + OV5647 + AM312 | Parts in hand |
| Bench wire camera load switch | Can cut camera 3.3 V |
| Measure sleep with C6 reset trick | Document mA |
| Measure one fake “button wake” cycle | mAh logged |

**Pass:** Sleep **< 1 mA** on hacked bench (target **< 50 µA** on carrier).

## R2 — Video spike

**Goal:** H.264 capture + short stream in ESP-IDF.

| Task | Done when |
|------|-----------|
| ESP-IDF camera bring-up (OV5647) | JPEG capture works |
| HW H.264 encode 1080p | Stream viewable in VLC 60 s |
| Wake → first frame | < 4 s |

## R3 — MQTT spike

**Goal:** Entities on live Mosquitto ([home-server](https://github.com/samirshah97/home-server)).

| Task | Done when |
|------|-----------|
| Implement topics per [03-mqtt.md](03-mqtt.md) | Discovery creates entities |
| Mosquitto ACL user per device | Auth works |
| Button/PIR simulated wake → notify | HA push with image |

## R4 — Doorbell SKU

**Goal:** Wall-mounted prototype with button + PIR.

| Task | Done when |
|------|-----------|
| Enclosure v1 print (PETG/ASA) | Mounts at door |
| Button + PIR wired | Both wake sources work |
| 10 presses → 10 notifications | Reliable |
| 24 h PIR false-trigger log | Acceptable rate |

## R5 — Camera SKU

**Goal:** Same firmware, camera enclosure, on-demand live view.

| Task | Done when |
|------|-----------|
| Enclosure v1 (bracket) | Mounted |
| `motionArmed` default **off** | Confirmed in NVS |
| HA Wake button → 90 s stream | Works from app |

## R6 — BLE provisioning

**Goal:** Onboard without reflashing.

| Task | Done when |
|------|-----------|
| Extended GATT on C6 | MQTT creds + area written |
| Align with [smart-home provisioning](https://github.com/samirshah97/smart-home/blob/main/docs/05-device-provisioning.md) | End-to-end from phone |

Uses generalized flow from [iphone-led-app](https://github.com/samirshah97/iphone-led-app) when custom app Phase 5 lands; interim: hardcode broker in dev or use ESP-IDF BLE prov example extended.

## R7 — Carrier PCB

**Goal:** Production-shaped board — drop dev-kit PHY/USB leakage.

| Task | Done when |
|------|-----------|
| Schematic: load switches, TP4056, PIR, button | Reviewed |
| PCB v1 fab | Assembled |
| Sleep matches R1 targets on product board | < 50 µA |

## Prototype BOM cost

See [hardware/BOM.md](../hardware/BOM.md) — ~**$55–70** for one doorbell prototype, ~**$45–55** for second camera unit (shared tools/spares).

## Future (explicitly later)

- Two-way audio (I2S mic + speaker)
- IR night vision sensor module
- Radar motion (Ring Pro–class zones)
- ESP32-C3 supervisor PMIC
- Mains-powered variant with continuous Frigate

## smart-home repo sync

When R3 completes, add a pointer in [smart-home/docs/devices/security-doorbell.md](https://github.com/samirshah97/smart-home/blob/main/docs/devices/security-doorbell.md) to this repo (replace obsolete Reolink/alarm content).
