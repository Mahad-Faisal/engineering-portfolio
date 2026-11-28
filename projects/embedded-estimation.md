# Embedded Battery State Estimation

[Portfolio home](../README.md) · [Related battery modeling code](https://github.com/Mahad-Faisal/BMS)

First and corresponding author of *Bounded neural correction of terminal-voltage predictions for embedded lithium-ion battery state-of-charge estimation*, submitted to the Journal of Energy Storage.

## Engineering problem

An equivalent-circuit battery model cannot represent every physical effect. A neural residual can compensate for some model mismatch, but an unconstrained correction can also interfere with the voltage innovation used by the physical state observer.

I developed a bounded correction within an adaptive dual extended Kalman filter, retaining a defined fraction of the original innovation for the physical estimation update.

## Implementation

- Physical battery modeling, adaptive state estimation and supervised residual learning.
- Evaluation with twelve measured drive-cycle records across three temperatures.
- Independent dual-microcontroller hardware-in-the-loop testing with an ESP32 plant and Renesas RA8M1 Cortex-M85 estimator connected by CAN.
- Embedded C, fixed-size numerical operations, CMSIS-NN and ARM Helium acceleration. The optimized INT8 implementation achieved a measured maximum task execution time of 37 µs.

The manuscript is under review. This overview is a summary of my work, not a publication of the manuscript or supplementary data.
