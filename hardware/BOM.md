# Bill of materials

Prices are approximate USD (2025–2026, AliExpress / Amazon / Waveshare). Adjust for your supplier.

## Prototype kit (one doorbell bench build)

| Qty | Part | Example source | ~Unit | ~Line | Notes |
|-----|------|----------------|-------|-------|-------|
| 1 | ESP32-P4-WIFI6 module | [Waveshare](https://www.waveshare.com/product/esp32-p4-wifi6.htm) | $14–20 | $18 | P4 + C6, MIPI-CSI |
| 1 | OV5647 MIPI camera | RPi Camera Module B / Waveshare bundle | $8–12 | $10 | 15-pin FFC; 5 MP |
| 1 | FFC cable 15-pin | Often bundled | $2 | $2 | 200 mm |
| 1 | AM312 mini PIR | Amazon / AliExpress | $1–2 | $2 | ~15 µA idle |
| 1 | Momentary button | 12 mm waterproof | $1 | $1 | Doorbell SKU |
| 1 | 18650 cell | Samsung INR18650-30Q or similar | $4–6 | $5 | 3000 mAh protected |
| 1 | 18650 holder | Single slot + wires | $1 | $1 | |
| 1 | TP4056 USB-C module | With protection IC | $1–2 | $2 | Charge + protect |
| 2 | Load switch breakout | SiP32508 / TPS22965 | $2 | $4 | Camera rail + optional C6 |
| 1 | Polyfuse 500 mA | Through-hole | $0.20 | $0.20 | 5 V rail |
| 1 | Resistors / caps | 100 µF, 10 k divider | $1 | $1 | Battery ADC, decoupling |
| 1 | Prototype PCB or perf | — | $5–15 | $10 | Bench only |
| — | **Subtotal electronics** | | | **~$56** | |
| 1 | PETG/ASA filament | Doorbell enclosure v0 | $3 | $3 | ~40 g |
| — | **Prototype doorbell total** | | | **~$59** | Excludes shipping, tools |

### Tools (one-time)

| Part | ~Cost | Notes |
|------|-------|-------|
| USB-C cable | $5 | Power + flash |
| Joulescope or uCurrent | $50–400 | Sleep current validation |
| Multimeter | — | |
| Soldering iron | — | |
| 3D printer access | — | Enclosure |

## Per-unit production BOM (target at scale ~10+)

### Shared electronics (both SKUs)

| Qty | Part | ~Unit | Notes |
|-----|------|-------|-------|
| 1 | ESP32-P4-WIFI6 module (or custom carrier + P4 + C6) | $15 | Volume discount possible |
| 1 | OV5647 camera module | $9 | |
| 1 | FFC 15-pin | $1 | |
| 1 | AM312 PIR | $1.50 | Populated both SKUs |
| 1 | Load switch (camera rail) | $0.80 | SiP32508 class |
| 1 | TP4056 + USB-C port | $1.50 | |
| 1 | 18650 protected 3000 mAh | $5 | |
| 1 | Holder + nickel strip | $1 | |
| 1 | Custom PCB (carrier) | $3–8 | JLCPCB @ qty 10 |
| 1 | Passives (LDO AVDD, divider, fuse) | $2 | See power doc |
| — | **Shared subtotal** | **~$39** | |

### SKU-specific

| SKU | Extra parts | ~Unit | Notes |
|-----|-------------|-------|-------|
| **Doorbell** | Membrane button, wall plate print | $2 | ASA/PETG outdoor |
| **Doorbell** | M3 standoffs, screws | $1 | |
| **Camera** | Second 18650 (optional) | $5 | Longer runtime |
| **Camera** | Bracket print | $2 | |
| — | **Doorbell unit total** | **~$42** | + enclosure |
| — | **Camera unit total** | **~$46** | 1× cell; **~$51** with 2× cell |

## Recommended first order (R1 spike)

Minimal cart to start [06-build-order.md](../docs/06-build-order.md) R1:

| Qty | Item |
|-----|------|
| 1 | Waveshare ESP32-P4-WIFI6 (module only) |
| 1 | RPi Camera (OV5647) or Waveshare bundle with FFC |
| 3 | AM312 PIR (spares + testing) |
| 2 | TP4056 USB-C |
| 2 | 18650 + holders |
| 2 | Load switch breakouts |
| 1 | Waterproof momentary button |

**Est. cart:** ~**$65–85** with shipping.

## Second unit (R5 camera SKU delta)

Reuse firmware; additional:

| Qty | Item | ~Cost |
|-----|------|-------|
| 0 | Duplicate electronics (if spare module) | $0–18 |
| 1 | Camera bracket enclosure print | $3 |
| 0 | Button | — |

## Part alternatives

| Primary | Alternative | Tradeoff |
|---------|-------------|----------|
| Waveshare ESP32-P4-WIFI6 | DFRobot FireBeetle 2 ESP32-P4 | Similar; verify pin map |
| OV5647 | IMX219 MIPI | Check P4 driver support first |
| AM312 | Panasonic EKMC1603113 | Better false-trigger immunity; larger |
| TP4056 | IP5306 power bank IC | Better load-sharing behavior |
| 1× 18650 doorbell | 2× parallel | Heavier; longer life |

## Not in BOM (out of scope)

- PoE switch, Reolink cameras, Coral TPU
- Alarm siren, contact sensors, keypads
- LD2410 mmWave (nightlight / thermostat project)

## Revision history

| Date | Change |
|------|--------|
| 2026-06-21 | Initial BOM for ESP32-P4 + C6 battery doorbell/camera platform |
