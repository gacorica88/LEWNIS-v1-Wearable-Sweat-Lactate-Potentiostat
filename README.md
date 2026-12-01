# LEWNIS v1: Wearable Sweat-Lactate Potentiostat

> [!NOTE]
> **Work in progress: first prototype arriving December 4, 2026.**
> Design, layout and circuit simulation are complete, and the boards have been ordered from JLCPCB. Bring-up and bench-test results will be posted here as they come in.

![3D render of the LEWNIS v1 board](images/board-3d.png)

LEWNIS is a small, battery-powered **potentiostat**: a circuit that holds an electrochemical sensor at a precise voltage and measures the tiny current it produces. Paired with a lactate-oxidase enzyme sensor, it measures **lactate in sweat**, a marker that rises during intense exercise and in serious conditions such as sepsis and shock. The goal is needle-free, continuous trend monitoring instead of repeated blood draws.

The board is a 60 × 40 mm, 2-layer PCB built around an **ESP32-C3** (RISC-V, Wi-Fi + Bluetooth LE), with a three-electrode analog front end, a 16-bit ADC, and USB-C charging for a single-cell Li-ion battery.

**Senior design project, 2026.** I designed the potentiostat hardware: the schematic, the PCB layout and the circuit simulations ([my role](#my-role)).

---

## Highlights

- **Three-electrode potentiostat front end:** control amplifier, transimpedance amplifier (TIA) and mid-rail reference built from two MCP6002 op-amps, biased by a 12-bit I²C DAC (MCP4725) and read by a 16-bit differential ADC (ADS1115).
- **Measures ±17.9 µA with 0.69 nA steps** (0.09 nA steps on the ADC's most sensitive range). The range can be widened to ±90 µA by swapping a single 0603 resistor.
- **Verified in simulation before ordering:** four LTspice tests (DC operating point, full-range sweep, bandwidth and step stability) all matched the expected values; the bandwidth came out at **174.98 Hz** against a calculated 175 Hz.
- **Low-noise 2-layer layout:** the sensitive working-electrode trace has zero vias, analog and digital nets are kept 0.5 mm apart by a design rule, both layers carry ground pours stitched by 30+ vias, and the board passes DRC with **0 errors**.
- **Complete power path:** USB-C input with ESD protection, 100 mA Li-ion charger with charge LED, automatic battery/USB load sharing, 3.3 V LDO and a ferrite-filtered analog supply.
- **Ready for assembly:** 62 components (25 unique part numbers) plus 10 test points, all sourced from LCSC for JLCPCB assembly.

## Specifications

| Parameter | Value |
| --- | --- |
| Board | 60 × 40 mm, 2 layers, JLCPCB design rules |
| Microcontroller | ESP32-C3-MINI-1-N4 (RISC-V, Wi-Fi + Bluetooth LE, 4 MB flash) |
| Sensor interface | 3 electrodes (working, reference, counter) on screw terminals |
| Cell bias | Set in firmware through a 12-bit DAC; working electrode fixed at 1.65 V |
| Current range | ±17.9 µA default (R<sub>f</sub> = 90.9 kΩ); up to ±90 µA with one resistor swap |
| Current resolution | 0.69 nA per step at ±2.048 V ADC range; 0.09 nA at ±0.256 V |
| Front-end bandwidth | 175 Hz (-3 dB) |
| ADC | ADS1115, 16-bit, differential, I²C with data-ready interrupt |
| Power | USB-C (5 V) or single-cell Li-ion; MCP73831 charger (100 mA); AP2112K 3.3 V LDO |
| Test access | 10 test points (all key analog nodes, UART, ground) |
| Tools | EasyEDA Pro, LTspice, Python |

## System architecture

**Signal chain**

```mermaid
flowchart LR
    MCU["ESP32-C3<br/>sets the bias"] -- "I²C" --> DAC["MCP4725<br/>12-bit DAC"]
    DAC -- "VSET" --> CA["Control amp<br/>MCP6002"]
    CA -- "drive" --> CE(["Counter<br/>electrode"])
    RE(["Reference<br/>electrode"]) -- "feedback" --> CA
    WE(["Working<br/>electrode"]) -- "sensor current" --> TIA["Transimpedance amp<br/>MCP6002, Rf = 90.9 kΩ"]
    VMID["Mid-rail reference<br/>1.65 V"] --> TIA
    TIA -- "VOUT, RC filter" --> ADC["ADS1115<br/>16-bit ADC"]
    VMID -- "RC filter" --> ADC
    ADC -- "I²C + data ready" --> MCU2["ESP32-C3<br/>reads and sends data"]
```

**Power**

```mermaid
flowchart LR
    USB["USB-C<br/>5 V"] --> SHARE["Load sharing<br/>SS14 + AO3401A"]
    USB --> CHG["MCP73831<br/>charger"] --> BAT["Li-ion cell"] --> SHARE
    SHARE --> SW["Power<br/>switch"] --> LDO["AP2112K<br/>3.3 V LDO"]
    LDO -- "3V3" --> DIG["ESP32-C3,<br/>pull-ups"]
    LDO --> FB["Ferrite<br/>filter"] -- "AVDD" --> ANA["Op-amps,<br/>DAC, ADC"]
```

The USB-C port also carries data straight to the ESP32-C3's native USB (through an ESD protection diode) for programming and logging.

## Schematic

![Full schematic](images/schematic.png)

One sheet in EasyEDA Pro, organised into seven blocks: USB-C and battery input, 3.3 V rails, ESP32-C3, DAC and ADC, analog front end, sensor ports, and buttons/debug. Block-by-block walkthrough: [docs/hardware-design.md](docs/hardware-design.md)

## How the front end works

![Analog front end as modelled in LTspice](images/sim-schematic.png)

*The analog front end as modelled in LTspice, with an electrical model of the sensor at bottom right.*

1. **Mid-rail reference.** The board runs from a single 3.3 V supply, so a buffered divider (R17/R18, U7B) creates V<sub>MID</sub> = 1.65 V. The working electrode (WE) is held at this voltage, which lets the circuit measure current flowing in either direction without a negative supply.
2. **Control loop.** The DAC sets V<sub>SET</sub>. The control amplifier (U8B) drives the counter electrode (CE) until the reference electrode (RE) sits exactly at V<sub>SET</sub>. The voltage the sensor sees is therefore

   $$E_{WE\text{ vs }RE} = V_{MID} - V_{SET}$$

   For the gold-nanoparticle / lactate-oxidase sensor, +0.30 V is needed, so firmware sets V<sub>SET</sub> = 1.35 V.
3. **Current measurement.** The transimpedance amplifier (U7A) converts the sensor current into a voltage:

   $$V_{OUT} = V_{MID} - I_{cell} \cdot R_f, \qquad R_f = 100\,\text{k}\Omega \parallel 1\,\text{M}\Omega = 90.9\,\text{k}\Omega$$

   A 10 nF capacitor across R<sub>f</sub> sets the bandwidth to 1 / (2π · 90.9 kΩ · 10 nF) ≈ 175 Hz, which filters noise while staying far faster than lactate changes.
4. **Differential readout.** The ADC measures V<sub>OUT</sub> - V<sub>MID</sub>, each through an identical 1 kΩ / 100 nF filter, so any drift or noise on the 1.65 V reference cancels out.

With the expected sensor sensitivity (about 5 µA per mM of lactate), typical currents are a few microamps, which sits comfortably inside the ±17.9 µA range.

## PCB layout

![Routed PCB layout](images/pcb-layout.png)

*Routed layout: top copper in red, bottom ground pour in blue, power nets colour-coded.*

<p align="center">
  <img src="images/board-3d-top.png" alt="3D view, top" width="49%">
  <img src="images/board-3d-bottom.png" alt="3D view, bottom" width="49%">
</p>

- **All parts on the top side.** The bottom layer is a solid ground pour, crossed only by a few short, planned jumpers.
- **The working electrode trace is the most sensitive net on the board** (currents down to nanoamps). It runs on the top layer only, with zero vias, along the shortest path, and no digital trace runs under the amplifier or its feedback parts.
- **Design rules by net class:** power 0.5 mm, analog 0.3 mm, digital 0.254 mm; 0.2 mm general clearance and a 0.5 mm analog-to-digital clearance rule.
- **ESP32-C3 antenna placed off the board edge** (about 5 mm overhang), Espressif's recommended placement, so no copper sits under the antenna.
- **Congestion solved by placement, not extra layers:** the pull-up resistors under the ESP32 were re-ordered to match its pin order and moved down 1.5 mm, which opened a 4 mm channel for the I²C and data-ready crossings.
- **Routed in small planned batches with a DRC check after each,** taking the board from 227 open connections to 0 errors, followed by a 3D review of connector overhangs, terminal orientation, pin-1 marks and diode polarity.

More detail: [docs/pcb-layout.md](docs/pcb-layout.md)

## Simulation and verification

The analog front end was rebuilt by hand in LTspice, with each MCP6002 modelled from its datasheet (gain, bandwidth, slew rate, output swing, current limit). The sensor was represented first by resistors, then by a Randles-circuit model of the real electrode. The LTspice files are in [simulation/](simulation/).

| Test | What it checks | Result |
| --- | --- | --- |
| 1. DC operating point | Bias voltages with a 1 µA test current | RE = 1.750 V, WE = 1.650 V, V<sub>OUT</sub> = 1.559 V, matching the hand calculation ✅ |
| 2. DC sweep | Usable measurement range | Linear over ±17.9 µA; the ADC input spans ±1.625 V, so the ADC uses its ±2.048 V range ✅ |
| 3. AC sweep | Bandwidth and loop stability | -3 dB at 174.98 Hz (calculated 175 Hz); control loop holds RE flat to ~100 kHz with no peaking ✅ |
| 4. Transient step | Stability with a realistic sensor model | Clean 300 mV step with no ringing; settles to 3.99 µA by 27 ms; matched an independent Python model within 1% ✅ |

![AC sweep with the cursor at the -3 dB point](images/sim-bandwidth.png)

*Test 3: the cursor on V(vout_tia) reads 174.98 Hz at -3.84 dB (the 100 kΩ test cell sets a -0.83 dB baseline).*

<p align="center">
  <img src="images/sim-dc-range.png" alt="DC sweep" width="41%">
  <img src="images/sim-step-response.png" alt="Step response, 0 to 60 ms" width="27.5%">
  <img src="images/sim-step-zoom.png" alt="Step response, zoomed" width="27.5%">
</p>

*Left: test 2, output against V<sub>SET</sub>, clipping 25 mV from each rail. Middle: test 4, 0–60 ms. Right: test 4 zoomed to 2.4–8.4 ms: RE steps to 1.35 V with no ringing.*

**What the simulation changed:** the step test showed the amplifier saturating for about 16 ms while the sensor's double layer charges. Ramping the DAC over ~100 ms instead keeps the charging current near 3 µA, so a soft start is on the firmware list.

More detail: [docs/simulation.md](docs/simulation.md)

## Key design decisions

| Decision | Why |
| --- | --- |
| Single 3.3 V supply with a 1.65 V virtual ground | Measures both current directions without a negative rail, keeping the board small and cheap |
| Differential ADC reading against V<sub>MID</sub> | Cancels reference drift and shared noise |
| R<sub>f</sub> made from two resistors in parallel | Range vs. resolution can be changed by hand-swapping one 0603 part (100 k → ±32.5 µA, 47 k → ±50.8 µA, 22 k → ±90.1 µA) |
| Zero-via, top-only working-electrode trace | Vias and long traces add leakage and pick-up on a nanoamp signal |
| Battery/USB load sharing with a PMOS | The board runs from USB when plugged in while the charger tops up the battery |
| Measure on battery only (operating rule) | Keeps the patient isolated from a wall charger during measurement |
| Worst-case cell current limited by R<sub>f</sub> | About 36 µA maximum at the default setting, even if the amplifier saturates |

## Project status

| Date (2026) | Milestone |
| --- | --- |
| Oct 23–Nov 3 | Schematic and BOM complete (0 schematic errors) |
| Nov 4–6 | PCB routed; DRC clean |
| Nov 8 | 3D mechanical review passed |
| Nov 10–18 | LTspice verification: all four tests passed |
| Nov | Ordered from JLCPCB |
| **Dec 4** | **Prototype arrives** |

### Next steps

- [x] Schematic capture
- [x] PCB layout and DRC-clean routing
- [x] Circuit simulation of the analog front end
- [x] Fabrication order
- [ ] Board bring-up: power rails, USB programming, I²C devices
- [ ] Dummy-cell bench test (1 kΩ CE–RE, 100 kΩ RE–WE; expected V<sub>OUT</sub> = 1.559 V)
- [ ] Firmware: DAC soft start, ADC readout, over-range flag, wireless streaming
- [ ] Sensor tests with gold-nanoparticle screen-printed electrodes and lactate oxidase in artificial sweat
- [ ] Calibration (zero offset + two-point)

<!-- After Friday: add a photo of the assembled board here, e.g.
![Assembled prototype](images/prototype.jpg)
-->

## Safety and ethics

This is a research prototype, **not a medical device**, and it has not been tested for clinical use. The design keeps cell currents in the microamp range, is intended to measure only on battery power, and would need testing against IEC 60601-1 (safety of medical electrical equipment) before any use on patients. The team's full discussion of public health, safety, privacy, cultural, environmental and economic factors is in [docs/design-considerations.md](docs/design-considerations.md).

## Repository contents

```
.
├── README.md
├── docs/
│   ├── hardware-design.md            circuit description, pin maps, power path
│   ├── pcb-layout.md                 layer strategy, design rules, routing process
│   ├── simulation.md                 LTspice method, models and full results
│   └── design-considerations.md      ethics and societal factors
├── hardware/
│   ├── README.md
│   └── BOM.csv                       bill of materials (LCSC part numbers)
├── simulation/
│   ├── README.md
│   ├── potentiostat_dc_sweep.asc     tests 1–2 (operating point, range)
│   ├── potentiostat_bandwidth.asc    test 3 (AC sweep)
│   └── potentiostat_step.asc         test 4 (step response, Randles sensor model)
└── images/                           schematic, layout, 3D renders, LTspice plots
```

## My role

The potentiostat hardware in this repository is my work:

- Schematic capture and component selection in EasyEDA Pro
- Full PCB placement and routing, design-rule setup, DRC and 3D review
- LTspice model of the analog front end, built from scratch and fitted to datasheets
- BOM preparation and JLCPCB ordering
- Set up for Lab Testing and Electrochemistry Research

---

© 2026 gacorica88 and the LEWNIS team. All rights reserved.
This repository is public for portfolio and review purposes only. No license is granted to copy, modify, manufacture, or distribute the design. Fabrication files are available to reviewers on request.
