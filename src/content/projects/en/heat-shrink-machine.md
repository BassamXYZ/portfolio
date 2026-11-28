---
title: "Heat-Press Packaging Line: PLC and HMI (Simulation)"
url: "heat-shrink-machine"
summary: "Siemens PLC logic and a touch-panel HMI for a conveyor and heat-press packaging cycle, built and tested in simulation."
date: "2025-06-29T12:00:00+03:00"
featured: false
order: 10
role: "University project, team of two"
tags: ["Industrial automation", "PLC", "HMI"]
stack: ["Siemens TIA Portal", "Ladder logic (LAD)", "SIMATIC HMI KTP700 Basic", "S5 timers"]
metrics:
  - label: "Press cycle"
    value: "5 s down, 10 s seal, 5 s up"
  - label: "Digital inputs / outputs used"
    value: "5 / 3"
image:
  url: "/images/plc-hmi-runtime.webp"
  alt: "Siemens HMI runtime screen showing Start and Stop buttons, sensor and motor indicators, and timer values"
---

## 01 — Overview

A conveyor carries a product to a heat press. A sensor detects it, the conveyor stops, the press comes down, seals for a fixed time, goes back up, and the conveyor restarts for the next product. We programmed this cycle in ladder logic for a Siemens PLC and built an HMI to operate and monitor it. It was a university project in industrial automation, supervised by Dr. Ahmad Al-Shihawi and Eng. Faisal Hamdou.

**It was tested in simulation only.** There was no physical machine, wiring or commissioning.

## 02 — Hardware configuration

Configured in TIA Portal:

- CPU 1513-1 PN, PS 25W 24VDC power supply
- DI 16×24VDC and DQ 16×24VDC/0.5A signal modules
- HMI: KTP700 Basic PN

## 03 — Process sequence

| Step | What happens | Duration |
| --- | --- | --- |
| 1 | Start (I0.0) runs the conveyor motor | until P1 |
| 2 | Position sensor P1 (I0.3) detects a product and stops the conveyor | |
| 3 | Press-down motor runs | 5 s |
| 4 | Sealing, press held down | 10 s |
| 5 | Press-up motor runs | 5 s |
| 6 | End-of-stroke sensor P2 (I0.4) restarts the conveyor for the next product | |

Stop (I0.1) and Overload (I0.2) reset the conveyor motor, and Overload also blocks both press motors.

## 04 — I/O map

| Tag | Address | Role |
| --- | --- | --- |
| Start / Stop | I0.0 / I0.1 | Operator commands |
| Over Load | I0.2 | Fault input |
| P1 Sensor / P2 Sensor | I0.3 / I0.4 | Product detected / end of stroke |
| Main Motor | Q0.0 | Conveyor |
| Piston Down Motor / Piston Up Motor | Q0.1 / Q0.2 | Press |
| Piston Down, Work, Piston Up timers | T0, T1, T2 | Cycle timing |

## 05 — Control logic

Four ladder networks:

1. **Start main motor.** Start or P2 sets Q0.0.
2. **Stop main motor.** Stop, Overload or P1 resets Q0.0.
3. **Piston down.** A rising edge on P1 triggers an `S_PEXT` pulse timer (5 s). Its output, ANDed with not-Overload, drives the press-down motor.
4. **Work and piston up.** The press-down output starts an `S_OFFDT` timer (15 s) that feeds an `S_ODT` timer (15 s). Measured from the start of the press-down motion, the press-down motor runs from 0 to 5 s, the press is held from 5 to 15 s, and the press-up motor runs from 15 to 20 s.

Two chained timers produce the whole sequence from one trigger, without a state machine or extra memory bits. Both press motors are interlocked with the Overload input.

## 06 — HMI

A KTP700 Basic screen, run in the WinCC runtime simulator, with:

- Start and Stop buttons
- Indicator lamps for P1, P2, Overload, Main Motor, Piston Up and Piston Down
- Live values of the three timers

The HMI has 13 tags, 12 bound to PLC tags and 1 internal screen-number tag.

## 07 — Limitations and next steps

- Press travel is **time-based**, not position-feedback: the program assumes 5 s of motion and never confirms that the press reached the bottom or top.
- Simulation only; sensor debouncing, wiring and real motor behavior were not tested.
- The only safety inputs are Stop and Overload; there is no emergency-stop circuit or fault latching.
- Next steps: replace the timer-only motion with limit-switch confirmation, add fault latching with an alarm, and rebuild the sequence as a state machine in SCL or GRAFCET.
