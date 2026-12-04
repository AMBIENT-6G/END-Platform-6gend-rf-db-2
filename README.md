# 6gend-rf-db-2

Passive Backscatter RF Daughter Board for the END Platform  
Part of the **AMBIENT-6G Energy Neutral Device (END) Platform**.
https://github.com/AMBIENT-6G/END-Platform

## Overview

The **6gend-rf-db-2** is an RF daughter board for the END Platform that enables **digital backscatter communication** through a simple two-load modulation architecture. The design allows an external RF carrier to be modulated by switching between two antenna load states, creating a backscattered signal without requiring an active RF transmitter.

The board is intended as a research platform for **ultra-low-power and energy-neutral wireless communication systems** where minimizing hardware complexity and power consumption is prioritized over spectral efficiency. The board interfaces with an END Platform main board through the standard 12-pin END Platform connector and provides direct digital control over the backscatter load states.

## Features

- Passive RF backscatter communication
- Two-load modulation architecture
- Ultra-low-power operation
- Digital control through END Platform GPIOs
- External RF carrier compatibility
- Integrated RF switching network based on the **ASWD-S2-0003-T**
- On-board antenna option
- SMA connector for external antennas
- END Platform compatible connector interface
- Simple hardware architecture suitable for backscatter research and experimentation

## Board Image

![Picture of the PCB design in KiCAD](6gend-rf-db-2.png)

## Hardware Architecture

### Backscatter Modulator

The board implements a digital backscatter transmitter using an **ASWD-S2-0003-T RF switch**. The RF switch alternates the antenna termination between two impedance states, creating modulated reflections of an incident RF carrier.

### Differential Control Generation

A **74AUP1G04 inverter** generates complementary control signals for the RF switch. This ensures that the two load states are selected in a mutually exclusive manner while maintaining a minimal component count and very low power consumption.

## Connector Pinout

The board follows the END Platform RF connector definition.

| Pin | Function |
|------|----------|
| 1 | VC1 Control |
| 2 | NC |
| 3 | VC2 Control |
| 4 | NC |
| 5 | GND |
| 6 | VCC |
| 7 | NC |
| 8 | NC |
| 9 | NC |
| 10 | NC |
| 11 | GND |
| 12 | VBAT |

## RF Interface

Backscatter communication is performed by connecting either an external antenna through the SMA connector or the on-board antenna. The antenna network can be tuned for the target operating frequency through the matching components in the RF path.

The board does not generate RF energy itself and therefore requires the presence of an external RF carrier source to enable communication.

## License

### CERN Open Hardware Licence Version 2 - Strongly Reciprocal (CERN-OHL-S-2.0)

This project is released under the **CERN Open Hardware Licence Version 2 - Strongly Reciprocal**.  
You may:

- Study the design
- Modify the design
- Manufacture the design
- Distribute the design

provided that derivative hardware designs remain available under the same license.

A copy of the license can be obtained from:

https://cern-ohl.2-e01b61】

## Citation

If you use this design in academic work, please cite:

> 6gend-rf-db-2: Passive Backscatter RF Daughter Board for the END Platform,  
> DRAMCO Research Group, KU Leuven.

## Contact

**DRAMCO Research Group**  
KU Leuven – Ghent Campus  
Gebroeders De Smetstraat 1  
9000 Ghent  
Belgium

END Platform Repository:  
https://github.com/AMBIENT-6G/END-Platform 【2-e01b61】