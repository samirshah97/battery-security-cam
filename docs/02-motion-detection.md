# 02 — Motion detection

How motion activation works on battery doorbells/cameras, how **Ring** does it, and what we implement.

## How Ring does it (battery vs wired)

| Product | Primary motion trigger | Camera role |
|---------|------------------------|-------------|
| Battery doorbells (Plus, etc.) | **PIR** (passive infrared — heat/motion) | Records clip after PIR; optional cloud person filter |
| Battery Doorbell Pro (2024+) | **Radar** (3D motion) + camera | Finer zones; fewer false alerts |
| Wired doorbells / cams | **Video motion** (pixel change) | Full motion zones + on-device/cloud AI |

Battery Ring products **do not** run continuous video analytics. A **low-power sensor** (PIR or radar) wakes the main processor and camera.

Our design follows the **battery path: PIR wake → capture → sleep**.

## What we implement

### Tier 1 — PIR wake (v1, recommended)

```
AM312 PIR (~15 µA) ──► RTC GPIO ──► wake P4+C6 ──► capture ──► MQTT ──► sleep
```

| Parameter | Value |
|-----------|-------|
| Sensor | **AM312** (or Panasonic EKMC for fewer false triggers) |
| Idle current | ~**10–15 µA** |
| Detection cone | ~100°, 3–5 m |
| Hold time | ~2 s (module dependent) |
| Wake pin | RTC-capable GPIO with pull-down; `esp_sleep_enable_ext0_wakeup()` |

Same wiring pattern as [ESP32-CAM + PIR tutorials](https://randomnerdtutorials.com/esp32-cam-pir-motion-detector-photo-capture/) — adapted for P4 module pins.

**Doorbell SKU:** PIR **on** by default (porch approach detection).  
**Camera SKU:** PIR **off** by default (mount-dependent false triggers); enable via HA `switch.motion_armed`.

### Tier 2 — Camera-only motion (not for battery v1)

Analyzing video frames while asleep requires **camera + ISP powered** → unacceptable battery drain. Reserve for a **future mains-powered** variant.

### Tier 3 — mmWave (not on this device)

| Sensor | Idle draw | Use case |
|--------|-----------|----------|
| AM312 PIR | ~15 µA | **Doorbell / outdoor motion wake** |
| RCWL-0516 | ~3 mA | Alternative motion trigger |
| LD2410 mmWave | ~70 mA | **Nightlight / thermostat** (indoor presence) — not always-on on battery cams |

Optional advanced pattern: PIR wakes → during active window only, poll mmWave briefly. **Not v1.**

## Two-stage detection (Ring-like, local)

```mermaid
flowchart LR
    PIR[PIR ~15µA] --> Wake[Wake + capture 5–15s]
    Wake --> MQTT[MQTT motion event + snapshot]
    MQTT --> HA[Home Assistant]
    HA --> Notify[Phone notification]
    HA --> Frigate[Optional: Frigate person filter on burst only]
```

1. **Firmware:** PIR → wake → JPEG burst + optional short H.264  
2. **HA (optional):** Frigate or image processing on **event frames only** — not 24/7  
3. **Automation:** notify on `binary_sensor.motion`; higher priority for `binary_sensor.doorbell`

Person filtering on the **NUC** costs zero device battery.

## Firmware motion policy

| Setting | Default (doorbell) | Default (camera) | HA entity |
|---------|-------------------|------------------|-----------|
| PIR armed | `true` | `false` | `switch.motion_armed` |
| Cooldown after event | 45 s | 45 s | `number.pir_cooldown_sec` |
| Min time between MQTT motion events | 60 s | 60 s | firmware |
| Ignore PIR during active window | yes | yes | — |

### Cooldown logic (pseudocode)

```c
void onPirEdge() {
  if (!motionArmed) return;
  if (millis() - lastEventMs < cooldownSec * 1000) return;
  wakeReason = WAKE_PIR;
  startWakeSequence();
}

void afterPublish() {
  lastEventMs = millis();
  enterDeepSleep();
}
```

### Physical false-trigger mitigation

- Hood or narrow FOV on PIR lens
- Do not aim at busy street, HVAC exhaust, or direct sun
- Keep Wi-Fi antenna **away** from PIR sensor
- Optional grounded foil shield between antenna and PIR (community workaround)

## Battery impact (3000 mAh cell, planning estimates)

| Scenario | Est. life |
|----------|-----------|
| Button only, ~5 rings/day | 1–3 months |
| PIR + ~15 motion events/day (no live view) | 2–6 weeks |
| Busy street, 50+ PIR/day | ~1–2 weeks — reduce sensitivity or disable |
| Each 60 s live view session | ~15–25 mAh |

Ring’s “6 month battery” assumes **low traffic**. Plan on **recharge every 2–8 weeks** for active porch installs.

## HA entities (motion-related)

| Entity | Component | Notes |
|--------|-----------|-------|
| Motion | `binary_sensor` | `device_class: motion`; ON during PIR-triggered event |
| Doorbell | `binary_sensor` | doorbell SKU; button press |
| Motion armed | `switch` | Enables/disables PIR wake in firmware |
| PIR cooldown | `number` | Seconds (optional) |

See [03-mqtt.md](03-mqtt.md) for discovery payloads and [05-ha-integration.md](05-ha-integration.md) for automations.

## Comparison summary

| Question | Answer |
|----------|--------|
| Does Ring use camera motion on battery? | **Mostly no** — PIR or radar wakes the camera |
| Can we do motion activation? | **Yes — PIR wake** |
| Camera analytics while asleep? | **No** |
| mmWave on doorbell? | **Not always-on** |
| Same board both SKUs? | **Yes** — populate PIR on both; defaults differ in NVS |
