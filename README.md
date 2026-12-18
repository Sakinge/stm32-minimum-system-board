# STM32 Minimum System Board + SpO2 Sensor Module (EasyEDA)

> Two boards designed with **EasyEDA**:
> 1. STM32F103C8T6 Minimum System Board (9 functional modules); 2. **MAX30102**-based SpO2 (blood oxygen) sensor breakout board.
> From schematic → board outline & placement → 2-layer routing → copper pour → 3D preview, **0 DRC errors**, with the project source file included in the repository.

![3D Preview](docs/pcb/05-3d.png)

---

## Project Files

| File | Description |
|---|---|
| [`hardware/stm32f103_minimum_system.epro2`](hardware/stm32f103_minimum_system.epro2) | EasyEDA project (1.1 MB), containing schematics and PCBs for both the minimum system board and the SpO2 module |

Open with **EasyEDA (Pro Edition)** to view all sheets, modify the design, and export Gerber / BOM files:

```
Open EasyEDA → File → Import → Select the .epro2 file
```

## Design Overview

| Item | Details |
|---|---|
| MCU | **STM32F103C8T6** (LQFP-48, Cortex-M3, 64 KB Flash / 20 KB RAM, up to 72 MHz) |
| Main Board Power | 5 V from USB Type-C → **ME6211C33M5G-N** LDO regulated to 3.3 V |
| Clock | 8 MHz external passive crystal + 2 × 16 pF load capacitors |
| Reset | Tactile push button + 10 K pull-up + 100 nF decoupling to GND |
| Debug / Programming | 4-wire SWD (SWDIO / SWCLK / 3.3 V / GND), compatible with ST-Link and DAP-Link |
| Boot Mode | BOOT0 / BOOT1 each with 10 K pull-down, 6-pin header jumper selection |
| IO Expansion | 2 × 20-pin headers (PH2.54-01-20PZD), all pins labeled on silkscreen |
| SpO2 Sensor | **MAX30102EFD+T** + **LP5907MFX-1.8** LDO + 3-channel MOSFET level shifter |
| EDA Tool | EasyEDA (Pro Edition) |
| Layers | 2-layer board, top layer routing + bottom layer ground pour |

## SpO2 Sensor Module

An independent breakout board connected to the main board via a 5-pin header (`+5V / GND / HV_SCL / HV_SDA / HV_INT`):

| Section | Design |
|---|---|
| Sensor | **MAX30102EFD+T** pulse oximeter / heart-rate sensor, I²C interface (`SCL`, `SDA`, `INT`) |
| Power | MAX30102 core supply requires 1.8 V, stepped down from 5 V to 1.8 V (VCC1V8) via **LP5907MFX-1.8/NOPB**, with 1 µF + 10 µF capacitors on both input and output |
| Level Shifting | 3-channel **SI2302CDS N-MOS** bidirectional level shifters converting 1.8 V `SCL/SDA/INT` to the main board's higher logic level, with 10 K pull-ups on both sides |
| Indicator | LED1 + 10 K current-limiting resistor indicating module power |
| Form Factor | Standalone breakout board connected via pin header, easily replaceable/upgradable |

![SpO2 Module Schematic](docs/schematic/11-spo2.png)

| Main Board + SpO2 Module | SpO2 Module PCB |
|---|---|
| ![](docs/pcb/08-main-with-spo2.png) | ![](docs/pcb/09-spo2-board.png) |

## Main Board Functional Modules

| Module | Design Notes |
|---|---|
| 🔌 **Power Supply** | 5 V from USB, ME6211 LDO outputs 3.3 V; dual-capacitor filtering (1 µF + 0.1 µF) on both input and output; USB D+/D− left unconnected (power only) |
| 💡 **Power & Status LEDs** | Two LEDs + 10 K current-limiting resistors, connected to PC13 |
| 🧹 **Decoupling** | 6 × 100 nF capacitors distributed between 3.3 V and GND, placed close to MCU power pins |
| 🔀 **BOOT Configuration** | BOOT0 / BOOT1 each with 10 K pull-down for default Flash boot; jumper caps allow switching to UART bootloader |
| 🛠️ **SWD Debug Port** | SWDIO / SWCLK brought out through 10 K series resistors, 4-wire debugger header |
| ⏱️ **Crystal Oscillator** | 8 MHz crystal + 2 × 16 pF, kept traces as short as possible with ground shielding |
| 🔄 **Reset Circuit** | NRST with 10 K pull-up, 100 nF capacitor to GND, and push button for power-on auto-reset + manual reset |
| 🧠 **MCU Core** | STM32F103C8T6 with all power, ground, BOOT, crystal, and debug pins |
| 📌 **GPIO Expansion** | Two 20-pin headers on left and right, arranged in "Power / GND / Reset / GPIO" order for easy jumper wiring |

### Module Schematics

| Power Supply | Status LEDs |
|---|---|
| ![](docs/schematic/01-power.png) | ![](docs/schematic/02-led.png) |

| Decoupling | BOOT Configuration |
|---|---|
| ![](docs/schematic/03-decoupling.png) | ![](docs/schematic/04-boot.png) |

| SWD Debug Port | Crystal Oscillator |
|---|---|
| ![](docs/schematic/05-swd.png) | ![](docs/schematic/06-crystal.png) |

| Reset Circuit | MCU Core |
|---|---|
| ![](docs/schematic/07-reset.png) | ![](docs/schematic/08-mcu.png) |

**GPIO Expansion Headers**

![](docs/schematic/09-headers.png)

**Overall Schematic**

![](docs/schematic/10-overall.png)

## PCB Design Workflow

| Step | Action |
|---|---|
| ① Board Outline | Draw rectangular board outline to define mechanical dimensions |
| ② Placement | Place MCU and crystal first, then connectors (USB, pin headers); group by function to minimize crossed ratlines |
| ③ Routing | Auto-routing baseline + manual adjustment of critical nets (crystal, power, reset) |
| ④ Copper Pour | Pour copper on top and bottom layers connected to GND; verify 0 DRC errors |

| ① Board Outline | ② Component Placement (with ratlines) |
|---|---|
| ![](docs/pcb/01-outline.png) | ![](docs/pcb/02-placement.png) |

| ③ Routing Complete | ④ Copper Pour |
|---|---|
| ![](docs/pcb/03-routing.png) | ![](docs/pcb/04-copper.png) |

Close-up details:

| MCU Footprint & Decoupling Caps | Trace Routing |
|---|---|
| ![](docs/pcb/06-footprint.png) | ![](docs/pcb/07-routing-detail.png) |

## Key Design Highlights

1. **Power Chain**: USB 5 V → ME6211 → 3.3 V, with one large and one small capacitor (1 µF + 0.1 µF) on both input and output for low-frequency energy storage and high-frequency decoupling.
2. **Crystal Proximity**: 8 MHz crystal and two 16 pF capacitors placed as close as possible to OSC_IN / OSC_OUT with short traces and no split-plane crossings.
3. **Reliable Reset**: NRST combines a 10 K pull-up, 100 nF filter capacitor, and tactile button to prevent false resets from power-on bounce.
4. **Default BOOT Levels**: Both BOOT0 and BOOT1 are pulled down to ensure booting from main Flash by default.
5. **Distributed Decoupling**: Six 100 nF capacitors distributed across power pins rather than clustered in one spot.
6. **2-Layer Copper Pour**: Solid ground plane on the bottom layer for short signal return paths.
7. **Dedicated SpO2 Supply**: MAX30102 requires 1.8 V, supplied by an independent LDO rather than a resistive divider to ensure stable sensor power.
8. **MOSFET Level Shifting**: Classic bidirectional N-MOS + dual pull-up scheme, avoiding dedicated level-shifter ICs for lower cost and arbitrary speed support.

## Known Limitations

*(Self-review notes, also documented inside the project file)*

- **No USB-to-UART bridge**: Firmware flashing requires SWD; one-click serial downloading is not supported.
- **No ESD or reverse-polarity protection**: Limited protection during hot-plugging.
- **No mounting holes**: Inconvenient to fasten onto mechanical enclosures.
- The SpO2 module's `INT` pin only has level shifting without an additional RC filter.

## Directory Structure

```
stm32-minimum-system-board/
├── README.md
├── hardware/
│   └── stm32f103_minimum_system.epro2   # EasyEDA project (main board + SpO2 module)
└── docs/
    ├── schematic/        # 9 main board modules + overall schematic + SpO2 module schematic
    └── pcb/              # Outline / placement / routing / copper pour / 3D / SpO2 board / close-ups
```

## Notes & Disclaimers

- The repository includes the **project source file**, but **does not include Gerber or BOM files**; these can be exported directly from EasyEDA when needed.
- Neither board has been **physically fabricated or soldered**; 3D previews and passing DRC only verify design-rule compliance, not hardware validation.
- Component symbols and footprints are taken from EasyEDA's built-in library and were not individually verified against physical part dimensions.
- This project was expanded from a coursework lab (with the SpO2 module added afterward), so the main board section matches the lab report screenshots.

## License

- Component symbols and footprints belong to EasyEDA and their respective library providers.
- Schematics, PCB layouts, and project files were created by the author and are released under the [MIT License](LICENSE).
