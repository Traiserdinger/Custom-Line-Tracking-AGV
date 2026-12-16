# Custom Differential-Drive Line-Tracking AGV

Hardware and mechanical design for a custom differential-drive **Automated Guided Vehicle (AGV)** built around an **STM32F103C8T6** main controller with full galvanic isolation between the motor power domain and the MCU logic domain.

| Assembled AGV Prototype | Main Controller PCB (3D) |
|---|---|
| ![AGV Prototype](docs/images/agv_prototype.jpg) | ![Main Controller PCB 3D](docs/images/pcb_3d_top.jpg) |

| | |
|---|---|
| **MCU** | STM32F103C8T6 (ARM Cortex-M3, 72 MHz, 8 MHz HSE) |
| **Motor Drivers** | 2× DRV8871DDA (3.6 A H-bridge, `ILIM` = 20 kΩ) for 2× JGA25-370 (130 rpm) DC geared motors with encoders |
| **Galvanic Isolation** | B0505S-3WR3 (power) · 2× ADUM1200ARZ (motor control signals) · HCPL-7840-300E (battery voltage sensing) |
| **Power Architecture** | XT30 input (3S / 12 V) → SMBJ15A TVS → TPS5430 5 V buck → RT9013-33GB (`+3.3`) & B0505S-3WR3 (`+5_ISO`) → AMS1117-3.3 (`+3.3_ISO`) |
| **PCB** | ~75 × 75 mm, 2-layer, designed in Altium Designer (`hardware/Kiệt Project PCB.PrjPcb`) |
| **Mechanical** | SolidWorks CAD assembly, CNC aluminum parts (`machining/`), 3D-printed parts (`3d-printed/`), kinematics & stability calculations |
| **Hardware Author** | Nguyễn Đức Trung (`Traiserdinger`) — Industrial University of Ho Chi Minh City (IUH) |
| **Mechanical Credit** | Mechanical CAD & calculations sourced from [`hubertto05/Custom-Line-Tracking-AGV`](https://github.com/hubertto05/Custom-Line-Tracking-AGV) |

---

## System architecture

```mermaid
flowchart LR
    BAT["12 V / 3S Battery<br/>XT30 J5 + SMBJ15A"] --> SW["Power Switch<br/>CN1 B2P-VH"]
    SW --> PWR["POWER Rail<br/>GND"]
    PWR --> DRV1["DRV8871DDA U2<br/>Motor 1"]
    PWR --> DRV2["DRV8871DDA U4<br/>Motor 2"]
    PWR --> BUCK["TPS5430 U7<br/>+5 V Buck"]
    BUCK --> LDO1["RT9013-33GB U8<br/>+3.3 V Primary"]
    BUCK --> PS1["B0505S-3WR3 PS1<br/>Isolated 5 V"]

    subgraph ISOLATED["Galvanically Isolated Logic Domain - GND1"]
        PS1 --> V5ISO["+5_ISO"]
        USB["USB-C J1"] -->|"SSA34 CR2"| V5ISO
        V5ISO --> LDO2["AMS1117-3.3 U6<br/>+3.3_ISO"]
        USB <--> CH340["CH340C U10<br/>USART3"]
        CH340 <--> MCU["STM32F103C8T6 U1"]
        MCU -->|"PB4/PB5, PB0/PB1"| ISO_SIG["2x ADUM1200ARZ<br/>U3, U5"]
        VSENS["HCPL-7840-300E U9<br/>Voltage Sense"] -->|"ADC PA7/PA2"| MCU
        LINE["5-ch Line Sensor<br/>J2"] --> MCU
        ENC["Motor 1 & 2 Encoders<br/>J3, J4"] --> MCU
        I2C["TCS34725 J6 &<br/>1.3-inch OLED J7"] <-->|"I2C1 PB8/PB9"| MCU
        MCU --> UI["Buzzer LS1, LEDs,<br/>START/MODE Buttons"]
    end

    ISO_SIG --> DRV1
    ISO_SIG --> DRV2
    PWR -->|"68k / 560R"| VSENS
```

## PCB layout

2-layer board (~75 × 75 mm) with a clear physical isolation split between the motor power domain (`GND`) and the MCU logic domain (`GND1`).

| Top Layer | Bottom Layer |
|---|---|
| ![PCB Top Layer](docs/images/pcb_top.png) | ![PCB Bottom Layer](docs/images/pcb_bot.png) |

## Schematic

The complete schematic, PCB layout print, and BOM are in [`docs/KietPCB_Schematic_and_Layout.pdf`](docs/KietPCB_Schematic_and_Layout.pdf).

| MCU & Isolated Sense (`MCU.SchDoc`) | Motor Drivers & Power (`MOTOR.SchDoc`) | Connectors & Buzzer (`Connector.SchDoc`) |
|---|---|---|
| ![MCU Schematic](docs/images/schematic_mcu.png) | ![Motor & Power Schematic](docs/images/schematic_motor.png) | ![Connectors Schematic](docs/images/schematic_connector.png) |

## Power rails

| Rail | Ground Domain | Regulator / Source | Voltage | Supplies |
|---|---|---|---|---|
| `+12` / `POWER` | `GND` | Battery via XT30 (`J5`), SMBJ15A TVS (`D5`), switch (`CN1`) | ~11.1–12.6 V | `U2`/`U4` DRV8871 motor drivers, `U7` TPS5430 buck, `U9` sense divider |
| `+5` | `GND` | TPS5430 (`U7`, 15 µH, SSA34) | 5.0 V | `U8` RT9013-33GB, `PS1` B0505S-3WR3, `U9` primary VDD1, `D4` BUCK LED |
| `+3.3` | `GND` | RT9013-33GB (`U8`) | 3.3 V | Primary side of `U3`/`U5` ADUM1200ARZ isolators, `D6` Isolate LED |
| `+5_ISO` | `GND1` | B0505S-3WR3 (`PS1`) or USB-C VBUS via SSA34 (`CR2`) | 5.0 V | `U6` AMS1117-3.3, encoders (`J3`/`J4`), OLED (`J7`), buzzer (`LS1`), `U9` VDD2 |
| `+3.3_ISO` | `GND1` | AMS1117-3.3 (`U6`) | 3.3 V | STM32F103C8T6 (`U1`), CH340C (`U10`), `U3`/`U5` logic side, line sensor (`J2`), TCS34725 (`J6`), ST-Link (`J8`) |

## STM32F103C8T6 pin map

| Peripheral / Function | Pin(s) | Signal Name(s) | Connector / IC |
|---|---|---|---|
| Line sensor (5-ch) | `PA0`, `PA1`, `PA4`, `PA5`, `PA6` | `LINE1` – `LINE5` | `J2` (B7B-XH-A) |
| Isolated battery voltage | `PA7`, `PA2` | `VOLTAGE_SENS+`, `VOLTAGE_SENS-` | `U9` (HCPL-7840-300E) |
| Motor 1 control (isolated) | `PB4`, `PB5` | `ISO1_IN1`, `ISO1_IN2` | `U3` (ADUM1200) → `U2` (DRV8871) |
| Motor 2 control (isolated) | `PB0`, `PB1` | `ISO2_IN1`, `ISO2_IN2` | `U5` (ADUM1200) → `U4` (DRV8871) |
| Motor 1 encoder | `PA8`, `PA9` | `MOTOR1_SIGA`, `MOTOR1_SIGB` | `J3` (B6B-XH-A) |
| Motor 2 encoder | `PB6`, `PB7` | `MOTOR2_SIGA`, `MOTOR2_SIGB` | `J4` (B6B-XH-A) |
| I²C1 (Color + OLED) | `PB8` (SCL), `PB9` (SDA) | `SCL`, `SDA` (4.7 kΩ pull-ups) | `J6` (TCS34725), `J7` (OLED) |
| USB-UART telemetry | `PB10` (TX), `PB11` (RX) | `USART3_TX`, `USART3_RX` | `U10` (CH340C) → `J1` (USB-C) |
| User buttons | `PC13`, `PB3` | `START`, `MODE` | `S1`, `S2` |
| Status LEDs | `PB12`, `PB13` | `HEARTBEAT`, `FAULT` | `D1`, `D2` |
| Passive buzzer | `PA3` | `BUZZER` | `Q1` (MMBT3904) → `LS1` |
| SWD debug | `PA13`, `PA14`, `NRST` | `SWDIO`, `SWCLK`, `RESET` | `J8` (5-pin ST-Link) |

## Repository structure

```
├── hardware/
│   ├── Kiệt Project PCB.PrjPcb                 Altium Designer project (open this)
│   ├── MCU.SchDoc, MOTOR.SchDoc, Connector.SchDoc  Hierarchical schematic sheets
│   ├── KietPCB.PcbDoc, KietPCB.step            2-layer PCB layout & 3D STEP model
│   ├── Library/                                Schematic, footprint & integrated libraries
│   ├── Project Outputs for Kiệt Project PCB/   Gerber X2, NC drill, BOM (.xlsx) & DRC reports
│   └── README.md                               Detailed hardware & fabrication notes
├── mechanical/
│   ├── cad/                                    SolidWorks assemblies/parts, drawings & STEP models
│   ├── machining/                              CNC / aluminum machining STEP files
│   ├── 3d-printed/                             3D-printable STL parts (chassis covers, brackets, payload tray)
│   ├── calculations/                           Kinematics & lateral/longitudinal stability diagrams
│   └── README.md                               Mechanical files index & attribution
├── docs/
│   ├── KietPCB_Schematic_and_Layout.pdf        Full schematic, PCB layout & BOM PDF
│   └── images/                                 Prototype photo, PCB 3D/top/bottom views & schematic previews
├── .gitignore
└── README.md
```

## Fabrication files

- **Main controller PCB:** Gerber X2 (`*.gbr`), NC drill (`*.TXT`, `*.DRR`), BOM (`Kiệt Project PCB.xlsx`), and DRC report are in [`hardware/Project Outputs for Kiệt Project PCB/`](hardware/Project%20Outputs%20for%20Ki%E1%BB%87t%20Project%20PCB).
- **CNC aluminum parts:** STEP files ready for machining are in [`mechanical/machining/`](mechanical/machining).
- **3D-printed parts:** STL meshes ready for slicing are in [`mechanical/3d-printed/`](mechanical/3d-printed).

## Opening the projects

- **Hardware (Altium Designer):** open `hardware/Kiệt Project PCB.PrjPcb`. See [`hardware/README.md`](hardware/README.md) for library notes.
- **Mechanical (SolidWorks):** open `mechanical/cad/laprapxe.SLDASM` (assembly) or `mechanical/cad/xekit.SLDDRW` (engineering drawing). See [`mechanical/README.md`](mechanical/README.md).

## Acknowledgements

- **Mechanical design, SolidWorks CAD, drawings, and kinematics calculations:** [`hubertto05/Custom-Line-Tracking-AGV`](https://github.com/hubertto05/Custom-Line-Tracking-AGV).
- **Main controller PCB hardware & 3D printing:** Nguyễn Đức Trung (`Traiserdinger`).

## License

Hardware design released under [CERN-OHL-S v2](https://ohwr.org/cern_ohl_s_v2.txt). Mechanical CAD files retain their original attribution to [`hubertto05/Custom-Line-Tracking-AGV`](https://github.com/hubertto05/Custom-Line-Tracking-AGV).
