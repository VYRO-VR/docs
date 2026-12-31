---
title: IBIS Tracker Overview
description: Specs, controls, and at-a-glance reference for IBIS trackers.
---

The IBIS tracker (currently shipping as **Ibis 2.0**, 2026 revision with a physical button) is VYRO VR's SlimeVR-compatible full-body tracker. This page is a quick reference; deeper instructions live under the section pages.

![Two IBIS trackers: small black squares with rounded corners, each with a single button on the top face](../../../assets/shop/trackers-pair.webp)

## Specs

| | |
|---|---|
| Weight | ~11 g |
| Height | < 8 mm |
| Battery | 120 mAh lithium-polymer (401230 cell) |
| Battery life | Around 50 hours typical; up to ~70 hours |
| IMU | ICM-45686 (R6) or LSM6DSV (R5) |
| Magnetometer | QMC6309H |
| Case | 3D printed: carbon-fibre-filled filament (R6) or ABS (R5) |
| Microcontroller | Nordic nRF52833 |
| Wireless | 2.4 GHz nRF ("Smol Slime" protocol) via the included USB receiver; range roughly 10 m / your playspace |
| Charging | USB-C, 5 V, around 80 minutes; charging dock optional |
| Auto-sleep | After ~15 minutes without movement |
| Drift / reset interval | Around an hour when walking and socialising; every ~10 minutes when dancing hard |
| Firmware | SlimeVR nRF tracker firmware (open source) |

## Controls

There is **one button** on the tracker — the small oval on the top face, which also carries the LED. Different press counts do different things.

![Close-up of an IBIS tracker showing the single button with the LED glowing through it](../../../assets/shop/tracker-button.webp)

| Action | Result |
|---|---|
| 1 press | Power on (when off) / **reset** (when already on) |
| 2 presses | **Side calibration** — IMU calibration on a flat surface, see below |
| 3 presses | Enter **pairing** mode (LED flashes blue once per second) |
| 4–5 presses | Enter **DFU** (firmware-update) mode — avoid unless intentional |
| Hold | Power off |

:::caution
The button behavior above matches VYRO VR's current shipping firmware. Generic Smol Slime firmware maps the button differently (hold for pairing, 4 presses for DFU), so if you flashed a non-VYRO build the counts may not match. Check the [Discord](https://discord.gg/vyrovr) if in doubt — and let us know so we can update this page.
:::

### Side calibration (2 presses)

Side calibration zeroes the gyroscope bias, which is the main source of slow drift. It is **not** mounting calibration — it doesn't care where the tracker is on your body.

1. Take the tracker off and press the button **twice**.
2. Set it down on a flat, still surface within a couple of seconds.
3. The LED cycles through **rainbow colours** while it calibrates and stops when it's done (older firmware: one flash → solid → 4 rapid flashes).
4. Pick it up and carry on.

Do this if one tracker drifts noticeably faster than the rest. Trackers ship calibrated, so most people never need it.

## LED at a glance

| LED behavior | Meaning |
|---|---|
| Comes on after a single press | Powered on |
| Short purple flash | Reset sent (single press while on) |
| Flashing blue once per second | Pairing mode (3 presses) |
| Rainbow cycling | Side calibration running |
| Solid then fades out (or just fades out) when you hold the button | Powering off (which one you see depends on firmware) |
| Slow fade / pulse plus a USB drive appearing on your PC | DFU mode |

Full reference: [LED Codes](/trackers/led-codes/).

## Where to go next

- First-time setup → [Quick Start](/getting-started/quick-start/)
- Pair / re-pair a tracker → [Pairing](/trackers/pairing/)
- Power and sleep behavior → [Powering On & Off](/trackers/powering-on-off/)
- Full LED reference → [LED Codes](/trackers/led-codes/)
