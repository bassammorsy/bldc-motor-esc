# BLDC Motor ESC

A three-phase brushless motor controller I designed for Husky Robotics in Altium Designer.

![3D render of the ESC, top side](esc-iso.png)

## Specs

| | |
|---|---|
| MCU | STM32G431CBT6 (Cortex-M4F, 170 MHz) |
| Gate driver | TI DRV8320S, configured over SPI |
| Power stage | 3× CSD88599Q5DC 60 V half-bridge power blocks |
| USB power | USB-C, 2× LM66100 power ORing |
| Logic power | LMR36015 buck, AP2112K 3.3 V LDO |
| Sensing | Back-EMF, TMP36 board temperature |
| PCB | 6 layers, 50 × 30 mm, 100 parts on both sides |

## What I did

- **Selected the parts:** the STM32G431 for its motor-control timers and analog, the DRV8320S smart gate driver, and three CSD88599Q5DC half-bridge power blocks.
- **Drew the schematic and placed the board** in Altium, then took it through fab, soldering and bench debugging.
- **Added a USB-C port** with LM66100 ideal-diode power ORing between USB and the battery.

## Design notes

**Power stage.** Each motor phase is one CSD88599Q5DC, a 60 V NexFET power block with the high-side and low-side MOSFETs of a half bridge in one 5 × 6 mm package. Keeping each switch node inside a single package keeps the high-current switching loop small, which means less ringing and less noise reaching the MCU and gate driver.

**Gate driver.** The DRV8320S runs from 6 to 60 V and generates its own gate-drive supply. Gate source/sink current, the VDS overcurrent threshold and fault behavior are set over SPI instead of strap resistors, so drive strength can be tuned on the bench without reworking the board.

**USB-C power ORing.** Two LM66100 ideal diodes OR USB power with the battery-side supply, so the logic runs from whichever source is present and neither can back-feed the other. A TPD2E001 clamps ESD on the data lines.

**Board and layout.** 6 layers, 50 × 30 mm, parts on both sides. The top carries the high-current path from battery pads to motor pads, so the power blocks sit right at the motor pads with the gate driver between them and the MCU. Logic power comes from an LMR36015 buck followed by an AP2112K 3.3 V LDO, with an SMBJ28A TVS on the input.

![3D render of the ESC, bottom side](esc-bottom.png)
