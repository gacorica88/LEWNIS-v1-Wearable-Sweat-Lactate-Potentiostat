# Simulation and verification

[← Back to README](../README.md)

Before ordering boards, the analog front end was simulated in **LTspice** to confirm its bias points, measurement range, bandwidth and stability. All four tests passed.

![LTspice schematic of the analog front end](../images/sim-schematic.png)

*The hand-built LTspice schematic, set up for test 4 (Randles sensor model at bottom right). The three `.asc` files are in [simulation/](../simulation/).*

## Approach

- **Only the analog front end is simulated.** The ESP32, USB-C, charger and connectors have no SPICE models and don't affect the measurement. The DAC is replaced by a voltage source (Vdac), the 3.3 V analog supply by an ideal source, and the ADC inputs are left open.
- **Copper parasitics are ignored.** At a 175 Hz bandwidth, trace capacitance and inductance are negligible.
- **The schematic was built by hand, block by block,** with an operating-point check after each block, rather than imported from the PCB tool (EasyEDA Pro's schematics can't be simulated in EasyEDA Std, and Pro's simulator was undocumented at the time).

| Real part | In the simulation |
| --- | --- |
| U7A: transimpedance amp | + input = VMID, − input = WE, output = VOUT_TIA |
| U7B: VMID buffer | + input = VMID_DIV, − input and output = VMID |
| U8B: control amp | + input = VSET, − input = RE, output = CTRL_OUT |
| R20 100 kΩ ∥ R21 1 MΩ ∥ C19 10 nF | WE ↔ VOUT_TIA |
| R19 1 kΩ, C20 10 nF | CTRL_OUT → CE; CTRL_OUT ↔ RE |
| R17, R18 100 kΩ, C16 100 nF | AVDD → VMID_DIV → GND |
| R14 + C13, R15 + C15 | ADC input filters (AIN0, AIN1) |
| U3 MCP4725 DAC | Voltage source Vdac |
| U8A spare half, decoupling capacitors | Left out (no effect on results) |

## Op-amp model

Microchip's own MCP6001 PSpice model would not converge in LTspice (the DC operating point never solved), a problem others have reported too. Instead, each op-amp uses LTspice's built-in **UniversalOpAmp2** (single-pole version with slew, output-swing and current limits), with parameters fitted to the MCP6001/2/4 datasheet:

| Parameter | Value | Datasheet basis |
| --- | --- | --- |
| Open-loop gain | 400k | 112 dB typical |
| Gain-bandwidth | 1 MHz | GBWP 1.0 MHz |
| Slew rate | 0.6 V/µs | 0.6 V/µs |
| Output current limit | 15 mA | Short-circuit current between ±6 mA (1.8 V) and ±23 mA (5.5 V) |
| Output swing | 25 mV from each rail | V<sub>OL</sub>/V<sub>OH</sub> within 25 mV of the rails (confirmed by test 2) |
| Input resistance | 10 TΩ | 10<sup>13</sup> Ω |
| Offset, noise | Off | Offset is removed by calibration |

## Dummy sensors

1. **Resistive cell:** R<sub>ce</sub> = 1 kΩ between CE and RE, R<sub>cell</sub> between RE and WE (47 kΩ or 100 kΩ). Gives exact, hand-checkable currents.
2. **Randles-circuit model of the real electrode** (for the stability test):
   - CE → (20 kΩ ∥ 5 µF) → 500 Ω solution resistance → solution node
   - Solution node → 5 kΩ → RE
   - Solution node → 200 Ω uncompensated resistance → (75 kΩ charge-transfer ∥ 1 µF double layer) → WE

## Results

### Test 1: DC operating point (`.op`), R<sub>cell</sub> = 100 kΩ, V<sub>SET</sub> = 1.75 V

File: `potentiostat_dc_sweep.asc` with R<sub>cell</sub> set to 100k and the `.dc` directive replaced by `.op`.

| Quantity | Simulated | Expected |
| --- | --- | --- |
| V(RE) | 1.750 V | V<sub>SET</sub> |
| V(WE) | 1.650 V | V<sub>MID</sub> |
| Cell current | 1.000 µA | (1.75 − 1.65) / 100 kΩ |
| V(VOUT_TIA) | 1.55909 V | 1.65 − 1 µA × 90.9 kΩ = 1.5591 V |
| Current split R20 / R21 | 0.909 µA / 0.091 µA | 10 : 1 |
| V(CTRL_OUT) | 1.752 V | V(RE) + 1 µA × (1 kΩ + 1 kΩ) |

✅ Every node matches the hand calculation.

### Test 2: measurement range (`.dc Vdac 0.2 3.1 5m`), R<sub>cell</sub> = 47 kΩ

File: `potentiostat_dc_sweep.asc`

<p align="center"><img src="../images/sim-dc-range.png" alt="DC sweep" width="70%"></p>

- V(RE) tracks V<sub>SET</sub> exactly across the whole sweep.
- V(VOUT_TIA) is linear between the rails and clips at about 3.275 V and 0.025 V, matching the 25 mV output swing.
- AIN0 − AIN1 spans **+1.625 V to −1.625 V**, i.e. **±17.9 µA**. The ADS1115 therefore uses its ±2.048 V range.

✅ Range confirmed.

### Test 3: bandwidth (`.ac dec 50 1 1Meg`), R<sub>cell</sub> = 100 kΩ

File: `potentiostat_bandwidth.asc`

![AC sweep](../images/sim-bandwidth.png)

- TIA output: **−3 dB at 174.98 Hz**, phase 135°. Calculated: 1 / (2π × 90.9 kΩ × 10 nF) = 175.1 Hz. The cursor reads −3.84 dB because the 100 kΩ test cell sets a −0.83 dB baseline (gain 90.9k / 100k).
- V(RE) is flat to about 100 kHz with no peaking, so the control loop is well damped.

✅ Bandwidth and control-loop response confirmed.

### Test 4: stability with the Randles model (`.tran 0 60m 0 1u`)

File: `potentiostat_step.asc`

<p align="center">
  <img src="../images/sim-step-response.png" alt="Step response, 0 to 60 ms" width="45%">
  <img src="../images/sim-step-zoom.png" alt="Step response, 2.4 to 8.4 ms" width="45%">
</p>

*Left: 0–60 ms. Top panel: V(re), V(we) and the cell voltage V(we) − V(re); bottom panel: V(vout_tia). Right: zoomed to 2.4–8.4 ms, where RE steps to 1.35 V with no ringing while WE dips and recovers.*

V<sub>SET</sub> steps from 1.65 V to 1.35 V at 5 ms (cell potential 0 → +0.3 V, the sensor's operating point).

| Observation | Simulated |
| --- | --- |
| V(RE) | Clean step to 1.35 V, no ringing |
| V(WE) minimum | ~1.24 V, recovers to 1.65 V by ~21.5 ms |
| TIA saturated | ~5.05 ms to ~21.5 ms (double-layer charging current exceeds the range) |
| Final V(VOUT_TIA) | 2.013 V (= 3.99 µA) by ~27 ms |
| Final cell potential | +0.30 V |

The result agrees with an independent Python transient model (WE minimum 1.239 V, saturation 5.07–21.48 ms, final 2.013 V, within 1% by 26.8 ms).

✅ Stable with a realistic sensor; no oscillation.

## Cross-check: loop stability

A Python small-signal model of both feedback loops gave:

| Dummy cell | Loop | Crossover | Phase margin |
| --- | --- | --- | --- |
| Resistive | Control amp (U8B) | 1.0 MHz | 89° |
| Resistive | TIA (U7A) | 0.76 MHz | 89° |
| Randles | Control amp (U8B) | 0.83 MHz | 90° |
| Randles | TIA (U7A) | 0.65 MHz | 91° |

## What the simulation changed

- **Firmware soft start.** A sudden 300 mV bias step saturates the TIA for ~16 ms while the electrode's double layer charges. Ramping V<sub>SET</sub> over ~100 ms keeps the charging current near 3 µA (1 µF × 0.3 V / 0.1 s), inside the range.
- **Bias setting.** The gold-nanoparticle / lactate-oxidase sensor works at +0.3 V, so V<sub>SET</sub> = 1.35 V. Its oxidation current drives V<sub>OUT_TIA</sub> above V<sub>MID</sub>.
- **Over-range flag.** Firmware should flag |AIN0 − AIN1| > 1.6 V and ignore the first seconds after switch-on.
- **Calibration.** Op-amp offset (up to 4.5 mV) could appear as up to ~50 nA of false current, so a zero reading plus a two-point calibration is planned.

## Planned bench test

Dummy cell on the real board: 1 kΩ from CE to RE and 100 kΩ from RE to WE, with V<sub>SET</sub> = 1.75 V. Expected: V<sub>OUT_TIA</sub> = 1.559 V and AIN0 − AIN1 = −0.091 V, matching test 1.
