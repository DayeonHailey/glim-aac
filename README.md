# Glim-AAC

Eye-gesture-based augmentative and alternative communication (AAC) wearable for people with ALS.

This repository documents the **hardware (PCB) design**. The firmware source code is not published yet
and will be released later.

## Objective

People with ALS gradually lose the ability to speak and use their hands, but often keep voluntary eye and
facial muscle control. Glim-AAC turns these residual signals into interface commands: eye movements
select a direction, and facial muscle activity confirms the intent, so the user can operate a
communication interface without hand input.

## Method

- Electrodes on a goggle-type wearable record eye movement (**EOG**) and facial muscle activity (**EMG**)
  through a multi-channel biopotential analog front end.
- A digital filter bank separates the two signals:

  | Path | Processing | Output |
  |------|------------|--------|
  | Shared | 60 Hz notch filter | line-noise-free signal |
  | EOG | 0.05–10 Hz band-pass, time-domain saccade detection | gaze direction (left / right / up / down) |
  | EMG | 20–450 Hz band-pass, RMS envelope | intent (e.g. blink, wink) |

- Detected gestures are passed to the user interface as `GestureEvent { Type, Timestamp, Confidence }`.

## System Overview

```
 Electrodes ─► Analog front end/ADC ──SPI──► nRF5340 ──UART / USB serial──► PC ─► Filter bank, gesture detection ─► UI
              (ADS1298)                  firmware: acquisition + streaming
```

## Custom PCB

- The v1 board integrates the acquisition chain and the MCU on a single board.
- Size: 58mm x 35mm


| Component | Role |
|-----------|------|
| ADS1298 | 8-channel biopotential analog front end (EOG / EMG) |
| Raytac MDBT53-1M (nRF5340) | MCU module with BLE |
| Electrode connectors | Direct connection to the wearable's electrodes |
| Per-channel symmetric RC input stage (49.9 kΩ, 100 pF) | Input filtering for each electrode pair |
| USB-C | Serial connection to a PC and 5 V power |
| Li-Po charger with PMOS load sharing, 3.0 V LDO | Battery or USB power |

The board was designed in KiCad.

![Rendering of the v1 board](hardware/images/v1_render.png)

## Hardware Files
- **Schematic:**
  <br>
  <p align="center"><img src = hardware/images/schematic.png /></p>
- **PCB layout:**
  <br>
  <p align="center"><img src = hardware/images/pcb_v1.png width="400" /></p>

## Firmware

Zephyr RTOS firmware for the nRF5340. It configures the analog front end over SPI, acquires samples
on every data-ready interrupt, and streams them to a PC over UART. It was developed on an nRF5340 DK
with an analog front end evaluation board and will be ported to the v1 board.

**The firmware source code will be released later.**

## Status

Research prototype under development.
