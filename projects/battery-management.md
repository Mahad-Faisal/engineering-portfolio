# Formula SAE — Accumulator Management System

[Portfolio home](../README.md) · [Public battery modeling and telemetry code](https://github.com/Mahad-Faisal/BMS)

I own accumulator management firmware development and hardware bring-up for Drexel Electric Racing. The system monitors a 75s6p lithium-ion accumulator and communicates battery operating limits and faults to the vehicle controller.

## My work

- Bring-up and hardware debugging of the AMS master/pack-monitor board and segment slave monitor boards, including the ADBMS6822/6830 isoSPI interface, current and temperature acquisition, and CAN integration.
- STM32F767/FreeRTOS firmware for measurement acquisition, integrity checks, coherent snapshots, fault supervision and current-limit reporting.
- Adaptive dual extended Kalman filter for state-of-charge and online resistance estimation; two-node thermal observer and predictive state-of-power limits.
- MATLAB/C software-in-the-loop and ESP32-to-STM32 CAN hardware-in-the-loop testing, including timing, fault injection and randomized numerical checks.

## System architecture

```mermaid
flowchart LR
    A[Segment monitor boards] <-->|isoSPI| B[AMS master / STM32]
    C[Pack current and temperature] --> B
    B --> D[Estimation and fault supervision]
    D --> E[Current limits and status]
    E -->|CAN| F[Vehicle controller]
    F -->|CAN| G[Motor controller]
```

Acquisition scheduling reduced nominal scan time from 60.5 ms to 31.2 ms in SIL. The physical integration bench connects the AMS, vehicle ECU and RA8T2 low-voltage motor-drive hardware over CAN.

The linked public repository contains battery models, parameterization work and telemetry examples. The team's current vehicle firmware is maintained separately.
