# Battery Security Cam

DIY **battery-powered video doorbell** and **battery-powered camera** on a shared ESP32-P4 + ESP32-C6 platform. Integrates with [Home Assistant](https://www.home-assistant.io/) via MQTT discovery — local-first, no vendor cloud.

Part of the broader [smart-home](https://github.com/samirshah97/smart-home) project.

## Products (two SKUs, one board)

| SKU | Wake sources | Enclosure |
|-----|--------------|-----------|
| **Doorbell** | Button + PIR motion + MQTT | Front-door mount + button |
| **Camera** | PIR (optional) + MQTT on-demand | Bracket / shelf mount |

## Design principles

- **Snapshot-first, stream-on-demand** — not 24/7 RTSP on battery
- **PIR wake** for motion (same pattern as Ring battery doorbells), not camera analytics while asleep
- **Connect-on-wake Wi-Fi** — full sleep between events for battery life
- **MQTT + HA discovery** — follows [smart-home MQTT conventions](https://github.com/samirshah97/smart-home/blob/main/docs/04-mqtt-conventions.md)
- **BLE provisioning** — extended GATT (Wi-Fi + MQTT creds) per [smart-home provisioning spec](https://github.com/samirshah97/smart-home/blob/main/docs/05-device-provisioning.md)

## Out of scope

- Whole-house alarm, sirens, keypads, contact sensors
- Continuous Frigate NVR ingest (optional event-burst clips only)
- mmWave always-on on the doorbell (reserved for nightlight / thermostat nodes)

## Documentation

| Doc | Contents |
|-----|----------|
| [docs/00-overview.md](docs/00-overview.md) | Goals, architecture, platform choice |
| [docs/01-device-spec.md](docs/01-device-spec.md) | Hardware, firmware behavior, wake state machine |
| [docs/02-motion-detection.md](docs/02-motion-detection.md) | PIR wake, Ring comparison, battery impact |
| [docs/03-mqtt.md](docs/03-mqtt.md) | Topics, discovery payloads, entities |
| [docs/04-power-architecture.md](docs/04-power-architecture.md) | Load switches, sleep targets, battery budget |
| [docs/05-ha-integration.md](docs/05-ha-integration.md) | Automations, notifications, optional Frigate |
| [docs/06-build-order.md](docs/06-build-order.md) | Phased research and build plan |
| [hardware/BOM.md](hardware/BOM.md) | Bill of materials (prototype + per-unit) |

## Status

**Planning / documentation only** — firmware and carrier PCB not started.

## Related repos

- [smart-home](https://github.com/samirshah97/smart-home) — architecture, MQTT contract, roadmap
- [home-server](https://github.com/samirshah97/home-server) — live HA + Mosquitto stack
- [iphone-led-app](https://github.com/samirshah97/iphone-led-app) — BLE provisioning reference (iOS)
