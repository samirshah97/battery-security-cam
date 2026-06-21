# 00 — Overview

## Goal

Build two battery-powered devices from **one shared electronics platform**:

1. **Video doorbell** — button press + motion-triggered capture + phone notification with snapshot
2. **Security camera** — on-demand live view + optional motion capture

Both integrate with **Home Assistant** over **MQTT discovery**, provisioned over **BLE**, remote access via **Tailscale** to HA (not by exposing the devices).

## Why this exists

The original [smart-home security-doorbell spec](https://github.com/samirshah97/smart-home/blob/main/docs/devices/security-doorbell.md) targeted PoE Reolink cameras + Frigate + alarm panel. This project **narrows scope** to:

- DIY **battery** doorbell + camera only
- **No** alarm, siren, keypad, or whole-house contact/motion fleet
- Motion on these devices via **PIR wake** (Ring-style), not a separate security sensor network

Indoor motion for automations (nightlight, thermostat setback) stays in other device types — lower priority.

## Platform decision: ESP32-P4 + ESP32-C6

| Requirement | ESP32-S3 | **ESP32-P4 + C6** | Linux (RV1106) |
|-------------|----------|-------------------|----------------|
| 1080p H.264 | No (MJPEG) | **Yes (HW encode)** | Yes |
| Battery deep sleep | Good | **Good (with power gating)** | Poor (~22–56 mA “sleep”) |
| BLE provisioning | Yes | **Yes (on C6)** | Hard |
| MQTT fleet fit | Yes | **Yes (ESP-IDF)** | Custom daemon |
| Frigate (event burst) | Poor | **Optional** | Excellent (mains) |

**Chosen:** [Waveshare ESP32-P4-WIFI6](https://www.waveshare.com/product/esp32-p4-wifi6.htm) class modules — Espressif’s split architecture (P4 = camera + H.264, C6 = Wi-Fi 6 + BLE), same pattern as commercial battery cameras and Espressif’s Matter camera reference.

## Operating model

Devices are **asleep almost always**. On wake:

1. Connect Wi-Fi (~2 s)
2. Capture snapshot + optional 10–60 s H.264 burst
3. Publish MQTT events / snapshot
4. Power down camera rail + Wi-Fi + sleep

**Not supported:** 24/7 RTSP, continuous Frigate record, camera-based motion while asleep.

## Topology

```mermaid
flowchart TD
    subgraph devices [Battery devices]
        DB[Doorbell SKU\nbutton + PIR]
        CAM[Camera SKU\nPIR optional]
    end
    subgraph server [Home server - Ubuntu Docker]
        Mosq[Mosquitto]
        HA[Home Assistant]
    end
    DB -->|MQTT discovery + events| Mosq
    CAM --> Mosq
    Mosq --> HA
    HA -->|notify + optional Frigate burst| Phone[iPhone via Tailscale]
    Phone -.->|Tailscale| HA
```

## Server requirements

Live stack: Docker HA + Mosquitto on Ubuntu N100-class NUC ([home-server](https://github.com/samirshah97/home-server)).

| Load | NUC impact |
|------|------------|
| MQTT snapshots | Negligible |
| 1–2 concurrent H.264 live views (~1 Mbps each) | Light |
| Frigate during 60 s wake window | Moderate burst only |

Bandwidth is **not** the constraint; **battery wake architecture** is.

## Glossary

| Term | Meaning |
|------|---------|
| **Wake window** | Period when P4+C6+camera are powered and Wi-Fi is up |
| **Connect-on-wake** | Wi-Fi off between events (best battery); entity shows offline between wakes |
| **PIR wake** | AM312 (or similar) triggers RTC GPIO → deep sleep exit |
| **Event burst** | Short H.264 clip + JPEG snapshots per trigger |
