# Micromouse Power Module

A two-layer PCB, designed in KiCad, that powers a small maze-solving robot. It was designed to drive four motors, charge the battery, monitor its voltage and current, and supply the other boards.

Built for the EEE3088F design project at the University of Cape Town, 2025. My part was the power module, from requirements and component selection to schematic, layout and testing.

![3D view of the power module](images/pcb-3d.png)

**Outcome:** the board was manufactured and fitted the robot, but it did not work fully. Several parts were missing after assembly, so charging and battery monitoring could not be tested, and the motor drivers could not run all four motors under load. The [test results](#test-results) and [lessons](#what-i-learned) are below.

## Requirements

| Area | Target |
| --- | --- |
| Motors | Drive 4 motors in both directions, up to 200 mA for each DC motor and 500 mA for each auxiliary motor |
| Charging | Two modes: 200 mA (slow) and 600 mA (fast) |
| Monitoring | Read battery voltage and current over I2C |
| Outputs | Switch two external loads |
| Size | No larger than 82 mm x 60 mm |
| Budget | Under $70, using parts from the JLCPCB library |

## Design

![Schematic of the power module](images/schematic.png)

*Schematic of the motor drivers, current sensor, battery charger and battery connector.*

### Component choices

| Function | Chosen | Compared with | Why |
| --- | --- | --- | --- |
| Motor driver | DRV8833 (two) | TB6612FNG | Built-in current regulation, small, and works from 2.7 V to 10.8 V |
| Battery charger | TP4056 | BQ2407x | Small and cheap, with the charge current set by a resistor |
| USB-C power | CH224K | STUSB4500 | Requests 9 V from the charger without any firmware |
| Battery monitor | INA219 | Required by the brief | Measures voltage and current over I2C |

### Two charging speeds

The TP4056 sets its charge current from the resistance on its `PROG` pin, roughly 1200 divided by the resistance in ohms. The design uses two resistors in series, and a transistor controlled by the microcontroller bypasses one of them:

| Mode | Transistor | Resistance | Calculated current |
| --- | --- | ---: | ---: |
| Slow | Off | 5.8 kΩ | about 207 mA |
| Fast | On | 1.8 kΩ | about 667 mA |

Both values are within the design targets. Slow charging is the default.

### Designing for testing

- **Test points** beside the current-sense resistors, to measure the real motor current.
- **Solder jumpers** on the USB-C data lines, to disconnect them if the 9 V request failed.
- **Larger resistors** in key places, so values could be changed by hand.

## PCB layout

![PCB layout in KiCad](images/pcb-layout.png)

The board plugs into the robot through a 2 x 16 pin header, which carries power, motor signals and communication.

| Signal | Microcontroller pins | Header pins |
| --- | --- | --- |
| Motor control, TIM4 | PD12 to PD15 | 4, 6, 8, 10 |
| Motor control, TIM3 | PC6 to PC9 | 24, 26, 28, 30 |
| External load switches | PD2, PD11 | 7, 25 |
| Fast charge | PB4 | 13 |
| I2C (clock, data) | PB8, PB9 | 16, 17 |
| UART (TX, RX) | PD5, PD6 | 12, 9 |
| 3.3 V, 5 V, 9 V | | 18, 20, 22 |
| Ground | | 19, 23 |

## Test results

| Test | Result | Details |
| --- | --- | --- |
| Fits the robot | Passed | Within 82 mm x 60 mm, with the headers aligned |
| Battery connector | Passed by inspection | A tutor checked the design. It wasn't tested with power because parts were missing |
| Motor current | Failed under load | Measured 140 mA (DC driver) and 420 mA (auxiliary driver) with no load, but could not supply all four motors under load |
| Battery monitoring | Not tested | The INA219 was missing from the assembled board |
| Charging modes | Not tested | The USB-C circuit was missing from the assembled board |

## What I learned

The main problem was not one circuit but the checks between design stages. The parts list sent for manufacturing did not match the schematic, so important components were never fitted.

For the next version I would:

1. **Check the parts list against the schematic and layout** line by line before ordering.
2. **Prototype the charging and monitoring circuits** separately before combining them on one board.
3. **Test the motor drivers under realistic loads** early, not only with no load.
4. **Bring the board up in stages,** with an expected reading for each step.
5. **Keep every design file in version control** from the start.

## Files

| File | Contents |
| --- | --- |
| `3088F.kicad_pro` | KiCad project settings |
| `images/` | Schematic, PCB layout and 3D view |

The schematic and board source files are not in this repository, so the images above show the design.

## Author

Mokhele Malepe
