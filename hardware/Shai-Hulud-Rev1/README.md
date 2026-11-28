# Shai-Hulud — REV 1 isolated SiC gate driver

A removable six-layer half-bridge gate-driver card for Dragon Drive, a Formula SAE traction inverter. I designed the schematics and PCB layout, including isolated bias circuits, adjustable gate strength, Kelvin references, device protection and hardware PWM permit.

![REV 1 KiCad preview](preview.png)

- [Full schematic (PDF)](schematic.pdf)
- Open `DER_B4_9.kicad_pro` in KiCad 9. Keep the local symbol, footprint and 3D model libraries next to the project.

## Design

The card uses TI UCC5881-Q1 isolated drivers with DESAT, UVLO and Miller clamping. Hardware logic gates PWM independently of firmware. The six-layer routing separates control and switching circuitry, with local bypassing and Kelvin-source returns. The removable card architecture supports bench characterization and serviceability.

The source is provided for engineering portfolio review, not as a manufacturing release.
