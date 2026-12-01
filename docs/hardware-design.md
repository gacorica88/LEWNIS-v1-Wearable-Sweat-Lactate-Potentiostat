# Hardware design

[← Back to README](../README.md)

The schematic is a single sheet in EasyEDA Pro (project `senior_v1`), organised into seven labelled blocks, and passes the schematic design check with 0 errors. This page walks through each block.

![Full schematic](../images/schematic.png)

## 1. Power

```mermaid
flowchart LR
    VBUS["USB-C VBUS<br/>5 V"] --> D2["D2 SS14<br/>Schottky"]
    D2 --> VSYS["VSYS"]
    VBUS --> U5["U5 MCP73831<br/>charger"]
    U5 --> VBAT["VBAT<br/>Li-ion cell on U6"]
    VBAT --> Q1["Q1 AO3401A<br/>P-MOSFET"]
    Q1 --> VSYS
    VBUS -. "gate" .-> Q1
    VSYS --> SW1["SW1<br/>slide switch"]
    SW1 -- "VSYS_SW" --> U2["U2 AP2112K<br/>3.3 V LDO"]
    U2 -- "3V3" --> L1["L1 ferrite<br/>BLM18AG601"]
    L1 -- "AVDD" --> AN["Analog parts"]
    U2 -- "3V3" --> DIG["ESP32-C3 and<br/>digital parts"]
```

| Block | Parts | How it works |
| --- | --- | --- |
| USB input | USBC1 (TYPE-C-31-M-12), R1/R2 5.1 kΩ | 5.1 kΩ pull-downs on CC1/CC2 identify the board as a USB-C sink, so any USB-C charger supplies 5 V |
| Charger | U5 MCP73831, R3 10 kΩ, LED1 + R4 1 kΩ | Single-cell Li-ion/Li-Po charger fed from VBUS. R3 on PROG sets the charge current to 100 mA (1000 V / 10 kΩ). LED1 runs from VBUS into the STAT pin, so it lights while the battery charges. Pins: 1 STAT, 2 GND, 3 VBAT, 4 VDD (VBUS), 5 PROG |
| Load sharing | D2 SS14, Q1 AO3401A, R5 100 kΩ | With USB present, VBUS feeds VSYS through D2 and holds Q1's gate high, so Q1 is off and the battery only charges. Without USB, R5 pulls the gate low, Q1 turns on and the battery feeds VSYS. Q1: pin 1 gate = VBUS, pin 2 source = VSYS, pin 3 drain = VBAT |
| Power switch | SW1 SK12D07VG4 | VSYS → VSYS_SW, which feeds both VIN and EN of the regulator |
| Regulator | U2 AP2112K-3.3 | 3.3 V LDO (pin 5 = 3V3) |
| Analog supply | L1 BLM18AG601 ferrite bead + 100 nF / 10 µF capacitors | Filters digital and radio noise from the 3.3 V rail to make a clean AVDD for the op-amps, DAC and ADC |
| Battery monitor | R6/R7 100 kΩ divider + C8 100 nF | Halves VBAT into the ESP32's ADC (GPIO3, VBAT_SENSE) |

## 2. Microcontroller and USB

U1 is an **ESP32-C3-MINI-1-N4** module (RISC-V, Wi-Fi + Bluetooth LE, 4 MB flash). Its native USB port is used for programming and data, so there is no separate USB-to-UART chip.

| U1 pin | Function | Net |
| --- | --- | --- |
| 3 | Power | 3V3 |
| 5 | GPIO2 (strapping pin) | 10 kΩ pull-up R10 |
| 6 | GPIO3 (ADC) | VBAT_SENSE |
| 8 | EN (reset) | R8 10 kΩ pull-up + C11 1 µF delay, SW2 to ground |
| 16 | GPIO10 | LED_STATUS → R22 1 kΩ → LED2 |
| 18 | GPIO4 | I2C_SDA (R12 4.7 kΩ pull-up) |
| 19 | GPIO5 | I2C_SCL (R13 4.7 kΩ pull-up) |
| 20 | GPIO6 | ADS_RDY (R16 10 kΩ pull-up) |
| 22 | GPIO8 (strapping pin) | 10 kΩ pull-up R11 |
| 23 | GPIO9 (BOOT) | R9 10 kΩ pull-up, SW3 to ground |
| 26 / 27 | GPIO18 / GPIO19 | USB D− / D+ through D1 |
| 30 / 31 | RXD0 / TXD0 | UART test points TP9 / TP8 |
| 1, 2, 11, 14, 36–53 | Ground | GND (pad 49 is the centre ground pad) |

- **ESD protection:** D1 (USBLC6-2SC6) sits between the USB-C data pins and the ESP32. The USB-C connector repeats D+ and D− on both sides of the plug (A6/B6 and A7/B7), and these are joined before D1.
- **Buttons:** SW2 = reset (EN), SW3 = BOOT. Holding BOOT while pressing reset enters the ROM bootloader.
- **Antenna:** the module's antenna end overhangs the top board edge by about 5 mm, so no copper sits under it.

## 3. Analog front end (potentiostat)

```mermaid
flowchart LR
    DAC["U3 MCP4725<br/>DAC"] -- "VSET" --> U8B["U8B<br/>control amp"]
    U8B -- "CTRL_OUT" --> R19["R19 1 kΩ"] --> CE["CE"]
    RE["RE"] --> U8B
    U8B -. "C20 10 nF" .- RE
    DIV["R17/R18 100 kΩ<br/>C16 100 nF"] -- "VMID_DIV" --> U7B["U7B buffer"]
    U7B -- "VMID 1.65 V" --> U7A["U7A TIA"]
    WE["WE"] --> U7A
    U7A -- "VOUT_TIA" --> F1["R14 1 kΩ<br/>C13 100 nF"] -- "AIN0" --> ADC["U4 ADS1115"]
    U7B -- "VMID" --> F2["R15 1 kΩ<br/>C15 100 nF"] -- "AIN1" --> ADC
```

### Op-amp pin maps (two MCP6002 dual op-amps, SOIC-8)

| Part | Pin 1 | Pin 2 | Pin 3 | Pin 4 | Pin 5 | Pin 6 | Pin 7 | Pin 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **U7** (TIA + VMID buffer) | VOUT_TIA | WE | VMID | GND | VMID_DIV | VMID | VMID | AVDD |
| **U8** (control amp + spare) | spare | spare | VMID | GND | VSET | RE | CTRL_OUT | AVDD |

U8's unused half has its output tied to its inverting input (pins 1–2) and its non-inverting input on VMID, so it sits quietly at mid-rail.

### Component values

| Function | Parts | Value | Notes |
| --- | --- | --- | --- |
| Mid-rail divider | R17, R18, C16 | 100 kΩ, 100 kΩ, 100 nF | AVDD / 2 = 1.65 V, buffered by U7B |
| TIA feedback | R20 ∥ R21 | 100 kΩ ∥ 1 MΩ = 90.9 kΩ | R21 is hand-swappable to change the range |
| TIA bandwidth | C19 | 10 nF | 175 Hz corner with 90.9 kΩ |
| Counter-electrode resistor | R19 | 1 kΩ | Isolates the op-amp output from the cell capacitance and limits fault current |
| Control-loop compensation | C20 | 10 nF | CTRL_OUT to RE |
| ADC input filters | R14/C13, R15/C15 | 1 kΩ / 100 nF | 1.6 kHz anti-alias filters, identical on both ADC inputs |
| DAC | U3 MCP4725 | 12-bit, I²C | Sets VSET in 0.8 mV steps |
| ADC | U4 ADS1115 | 16-bit, I²C | Differential AIN0 − AIN1, PGA ±0.256 V to ±6.144 V, data-ready on ADS_RDY |

### Operating equations

- Cell potential: **E<sub>WE vs RE</sub> = V<sub>MID</sub> − V<sub>SET</sub>**
- TIA output: **V<sub>OUT_TIA</sub> = V<sub>MID</sub> − I · R<sub>f</sub>**, where I is the current flowing from the cell into the working electrode. Oxidation current (as in lactate sensing) drives V<sub>OUT_TIA</sub> above 1.65 V.
- ADC reading: **AIN0 − AIN1 = V<sub>OUT_TIA</sub> − V<sub>MID</sub> = −I · R<sub>f</sub>**
- Full-scale current: ±1.625 V / 90.9 kΩ = **±17.9 µA**
- Current per ADC step: 62.5 µV / 90.9 kΩ = **0.69 nA** (±2.048 V range), 7.8 µV / 90.9 kΩ = **0.09 nA** (±0.256 V range)

### Range options

Swapping R21 (and C19 to keep the 175 Hz bandwidth) trades range for resolution:

| R21 | R<sub>f</sub> | Range | Step at ±2.048 V | C19 for 175 Hz |
| --- | --- | --- | --- | --- |
| 1 MΩ (default) | 90.9 kΩ | ±17.9 µA | 0.69 nA | 10 nF |
| 100 kΩ | 50.0 kΩ | ±32.5 µA | 1.25 nA | 18 nF |
| 47 kΩ | 32.0 kΩ | ±50.8 µA | 1.95 nA | 27 nF |
| 22 kΩ | 18.0 kΩ | ±90.1 µA | 3.47 nA | 47 nF |

### Sensor

The target sensor is a gold-nanoparticle screen-printed electrode (carbon working and counter electrodes, silver pseudo-reference) coated with lactate oxidase. Published results for this sensor type use +0.3 V versus the silver reference, with a sensitivity of about 5.1 µA per mM, so firmware sets **V<sub>SET</sub> = 1.35 V** and expects currents of a few microamps.

## 4. Connectors, indicators and test points

| Part | Function |
| --- | --- |
| U6 | Battery screw terminal (3.5 mm pitch) |
| U9 | Sensor terminal: pin 2 = WE, pin 1 = RE |
| U10 | Sensor terminal: pin 2 = CE, pin 1 = GND |
| LED1, LED2 | Green 0603 LEDs: LED1 = charging, LED2 = firmware status |
| TP1–TP6 | WE, RE, CE, VMID, VOUT_TIA, VSET |
| TP7, TP10 | Ground |
| TP8, TP9 | UART TX, UART RX |

The full parts list is in [hardware/BOM.csv](../hardware/BOM.csv).
