# Rheem Manufacturing — Embedded Controls Software Engineering

[Portfolio home](../README.md)

January–September 2025 · Engineering co-op

Worked on commercial motor-drive and HVAC control firmware across Renesas RX microcontrollers, from peripheral setup and board bring-up through equipment-level debugging and validation.

## Motor-drive firmware

Developed embedded C for a three-phase variable-speed drive, including PWM and ADC synchronization, timer capture, hardware fault handling, sensorless motor-control integration, sensor interfaces and bootloader integration.

## Hardware and firmware troubleshooting

Investigated intermittent watchdog resets during equipment testing. Connecting the debugger changed the electrical behavior, so I used firmware instrumentation and serial diagnostics to identify the failure path. The resulting work involved bounded peripheral waits, recovery logic, signal filtering and coordination with hardware engineers.

## RTOS and tools

Migrated a commercial HVAC controller from bare metal to FreeRTOS, working on task organization, timing, peripheral integration and alarm handling. Integrated serial communications on multiple targets and developed a Python/PyQt configuration utility with binary conversion and CRC handling.

This page describes my individual engineering experience. Employer source code, internal schematics, test records and product documentation are not distributed here.
