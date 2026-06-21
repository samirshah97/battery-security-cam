# 04 — Power architecture

Battery life is determined by **what stays powered between events**, not by encoder choice alone.

## Target sleep current (product board)

| Block | Target | Notes |
|-------|--------|-------|
| P4 + C6 + camera | **0 mA** (rails off) | Load switches |
| AM312 PIR | ~15 µA | Always on |
| Button circuit | ~0 µA | GPIO pull |
| Battery monitor | ~1 µA | High-Z ADC between reads |
| **Total sleep** | **< 50 µA** | Excluding cell self-discharge |

Dev boards (ETH PHY, USB-UART, C6 always on) measure **33–90 mA** in “deep sleep” — **not valid** for product planning.

## Mandatory hardware

### 1. Camera rail load switch

OV5647 and regulators can draw **20–110 mA** even when the SoC sleeps unless power is cut.

- Use a load switch (e.g. SiP32508, TPS22965) on camera **3.3 V**
- Sequence: `camera_off()` → delay → `deep_sleep()`

### 2. C6 Wi-Fi shutdown

On ESP32-P4-WIFI6 modules, **C6 may stay active when P4 sleeps** (~33 mA reported).

- Hold C6 in reset via GPIO before P4 deep sleep (module-specific — verify Waveshare schematic)
- Alternative v2: **connect-on-wake only** — full power cycle both chips each event

### 3. High-PSRR LDO for camera AVDD

Image sensor analog rail is noise-sensitive (see Richtek AN068). Use a dedicated LDO with **>40 dB PSRR @ 1 kHz** for AVDD when designing custom carrier.

### 4. Connect-on-wake Wi-Fi (v1 policy)

| Mode | Sleep battery | HA availability |
|------|---------------|-----------------|
| **Connect-on-wake** (chosen) | Best | Offline between events |
| C6 modem-sleep + MQTT | +10–30 mA average | Always “online” |

## Active power (planning)

| State | Current (order of magnitude) |
|-------|------------------------------|
| Wi-Fi assoc + MQTT | 150–250 mA |
| + Camera + H.264 1080p | 380–800 mA peak |
| PIR only (sleep) | 0.015 mA |

Espressif bare P4 module: **~8 µA** deep sleep, **~24 mA** active (no camera workload) per IDF measurement docs.

## Wake energy budget (3000 mAh cell)

| Event | Est. mAh |
|-------|----------|
| Button / PIR (snapshots only, ~10 s awake) | 25–45 |
| + 60 s H.264 stream | +15–25 |
| PIR idle (24 h) | ~0.4 |
| Deep sleep leakage (50 µA, 24 h) | ~1.2 |

### Estimated life

| Usage | Est. days on 3000 mAh |
|-------|----------------------|
| 5 button presses/day | 45–90 |
| 5 buttons + 15 PIR/day | 14–35 |
| 50 PIR/day | 7–14 |
| 4× 2 min live view/day | 20–40 |

Validate on carrier PCB with Joulescope or uCurrent — treat tables as **planning bounds**.

## Sleep entry sequence (firmware)

```
1. Stop H.264 / RTSP server
2. MQTT publish offline (retained availability)
3. Disconnect Wi-Fi / shutdown C6
4. camera_power_off() via load switch
5. Configure RTC GPIO wake sources (PIR, button)
6. gpio_hold_en() on C6 reset / camera enable if needed
7. esp_deep_sleep_start()
```

## Wake exit sequence

```
1. Boot, identify wake cause (ext0 button / ext0 PIR / MQTT pending in RTC mem)
2. camera_power_on()
3. C6 enable, connect Wi-Fi
4. MQTT online + discovery if first boot
5. Run capture / stream per wake reason
6. Cooldown timer for PIR
7. Sleep entry sequence
```

## v2 optional: ESP32-C3 supervisor

If integrated module sleep remains > 1 mA:

- C3 always powered at **µA** (button, PIR, BLE prov, battery ADC)
- C3 enables **PMIC enable** to entire P4+C6+camera rail
- Matches TI TIDA-010224 / commercial doorbell architecture

Not required for R1 prototype if connect-on-wake + load switch meets targets.

## Prototype measurement checklist (R1)

- [ ] Sleep current with camera switch OFF
- [ ] Sleep with C6 held in reset
- [ ] mAh per button event (no stream)
- [ ] mAh per PIR event (no stream)
- [ ] mAh per 60 s stream
- [ ] False PIR rate over 24 h bench install
