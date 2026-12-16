# Main Controller PCB (Altium Designer)

Custom 2-layer (~75 × 75 mm) main controller board for the differential-drive line-tracking AGV, designed in **Altium Designer** with 3 schematic sheets and full galvanic isolation between the motor power domain (`GND`) and logic domain (`GND1`).

| 3D View | Top Layer | Bottom Layer |
|---|---|---|
| ![Main Controller PCB 3D](../docs/images/pcb_3d_top.jpg) | ![PCB Top Layer](../docs/images/pcb_top.png) | ![PCB Bottom Layer](../docs/images/pcb_bot.png) |

## Hardware blocks

| Block | Parts |
|---|---|
| MCU | STM32F103C8T6 (48-LQFP), 8 MHz external crystal (`Y1`), SWD header (`J8`) |
| Motor drivers | 2× DRV8871DDA (`U2`, `U4`, 3.6 A H-bridge, `ILIM` = 20 kΩ, 47 µF bulk caps) |
| Digital isolation | 2× ADUM1200ARZ (`U3`, `U5`, dual-channel digital isolators for motor PWM/DIR) |
| Isolated voltage sense | HCPL-7840-300E (`U9`, differential isolation amplifier, 68 kΩ / 560 Ω divider) |
| Isolated DC-DC | B0505S-3WR3 (`PS1`, 5 V → 5 V isolated supply for `+5_ISO`) |
| Primary power | XT30 (`J5`), SMBJ15A TVS (`D5`), switch header (`CN1`), TPS5430 5 V buck (`U7`), RT9013-33GB 3.3 V LDO (`U8`) |
| Logic power | AMS1117-3.3 (`U6`), USB-C VBUS diode-OR via SSA34 (`CR2`) |
| USB-UART | USB Type-C 16-pin (`J1`, 5.1 kΩ CC pulldowns) + CH340C (`U10`) on `USART3` |
| Connectors | 5-ch line sensor (`J2`), Motor 1 & 2 + encoders (`J3`, `J4`), TCS34725 color sensor (`J6`), 1.3" OLED (`J7`), ST-Link (`J8`) |
| User interface | `START` (`S1`) and `MODE` (`S2`) tactile buttons, `HEARTBEAT` (`D1`) & `FAULT` (`D2`) LEDs, 9 mm passive buzzer (`LS1` via `Q1` MMBT3904) |

## Files

| Path | Content |
|---|---|
| `Kiệt Project PCB.PrjPcb` | Altium project (open this) |
| `MCU.SchDoc`, `MOTOR.SchDoc`, `Connector.SchDoc` | Schematic sheets |
| `KietPCB.PcbDoc` | 2-layer PCB layout |
| `KietPCB.step` | 3D STEP model of the assembled PCB |
| `Kiệt Project PCB.OutJob` | Altium Output Job configuration |
| `Library/` | Integrated (`.IntLib`), schematic (`.SchLib`), PCB footprint (`.PcbLib`), and 3D STEP libraries |
| `Project Outputs for Kiệt Project PCB/` | **Fabrication outputs:** Gerber X2 (`*.gbr`), NC drill (`*.TXT`, `*.DRR`), BOM (`Kiệt Project PCB.xlsx`), and DRC reports |

Related:
- Full schematic, layout print & BOM PDF: [`docs/KietPCB_Schematic_and_Layout.pdf`](../docs/KietPCB_Schematic_and_Layout.pdf)
- Schematic & layout previews: [`docs/images/`](../docs/images)
- Mechanical assembly integrating `KietPCB.step`: [`mechanical/cad/`](../mechanical/cad)

## Opening the project

1. Open `Kiệt Project PCB.PrjPcb` in Altium Designer.
2. All custom integrated and schematic/PCB libraries are bundled under `Library/`. If any library link is missing, add `Library/` via *Preferences → Data Management → File-based Libraries*.
