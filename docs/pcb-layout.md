# PCB layout

[← Back to README](../README.md)

| Property | Value |
| --- | --- |
| Size | 60 × 40 mm |
| Layers | 2 |
| Tool | EasyEDA Pro |
| Fabrication | JLCPCB (standard design rules) |
| Components | All on the top side |
| Final DRC | 0 errors |

![Routed PCB layout](../images/pcb-layout.png)

*Routed layout: top copper in red, bottom ground pour in blue, power nets colour-coded (VBUS orange, VBAT green, VSYS lilac, VSYS_SW magenta, 3V3 cyan, AVDD light green).*

<p align="center">
  <img src="../images/board-3d-top.png" alt="3D view, top" width="49%">
  <img src="../images/board-3d-bottom.png" alt="3D view, bottom" width="49%">
</p>

## Layer strategy

- **Top layer:** every component and almost every track.
- **Bottom layer:** a solid ground pour, crossed only by short planned jumpers where two nets have to cross.
- **Top-layer ground pour** fills the remaining space and is stitched to the bottom pour, which heals any gaps the jumpers cut.
- **Working electrode (WE):** top layer only, **zero vias**, as short as possible. It carries nanoamp-level currents and is the most noise-sensitive net on the board.
- **Keep-out under the analog front end:** no digital track (I²C, UART, USB, LED, data-ready) runs on the bottom layer under the TIA, the WE trace or the feedback network.

## Design rules

| Rule | Value |
| --- | --- |
| Track width, power class (3V3, AVDD, GND, VBAT, VBUS, VSYS, VSYS_SW) | 0.5 mm default, 0.25 mm minimum |
| Track width, analog class | 0.3 mm |
| Track width, digital (default) | 0.254 mm |
| Clearance, general | 0.2 mm (track, pad and via) |
| Clearance, analog ↔ digital nets | 0.5 mm |
| Clearance, copper to board edge and pours | 0.3 mm |
| Vias | 0.61 mm outer, 0.305 mm drill |
| Track corners | 45° only |

**Net classes**

- Analog: WE, RE, CE, VOUT_TIA, CTRL_OUT, VSET, VMID, VMID_DIV, both ADC filter nodes
- Digital: I2C_SDA, I2C_SCL, UART_TX, UART_RX, USB_DP, USB_DN, the USB-C data pairs, LED_STATUS, ADS_RDY

## Routing process

Routing was done in small batches, most sensitive nets first. After each batch the design-rule check (DRC) was run and the per-net list of open connections was compared with the expected count before moving on.

| Step | Nets | Open connections after |
| --- | --- | --- |
| Setup | Rules, net classes, test-point placement | 226 |
| 1 | VBAT to the battery-sense divider (bottom jumper) | 224 |
| 2 | WE (top only, zero vias) | 218 |
| 3 | RE (bottom jumper along the board edge) | 213 |
| 4 | CE (bottom jumper) | 209 |
| 5 | VOUT_TIA (bottom jumper to the ADC filter) | 203 |
| 6 | CTRL_OUT, VMID_DIV, op-amp spare half | 193 |
| 7 | VMID (bottom jumper) | 188 |
| 8 | VSET | 185 |
| 9 | AVDD (including a bottom jumper under the I²C lines) | 173 |
| 10 | ADC input filters, first ground links | 162 |
| 11 | Pull-up row moved; 3.3 V supply | 148 |
| 12 | Short digital links: LED, UART, EN, strapping pins | 128 |
| 13 | I²C, data-ready, BOOT, battery sense | 114 |
| 14 | USB data (bottom lanes under the ESP32) | 100 |
| 15 | ADC ground under the chip body | 98 |
| 16 | Ground pours on both layers + ESP32 ground-pad vias | 10 |
| 17 | Remaining ground islands | 0 |
| 18 | 27 stitching vias, silkscreen | **0** |

## Problems solved during layout

**USB-C data pins interleave.** A USB-C receptacle repeats D+ and D− on both sides of the plug, and in a single pad row the two pairs alternate. One pair (A6/B6) is joined on top with a short U-shaped track; the other (A7/B7) drops through two tented vias under the receptacle, joins on the bottom layer and comes back up next to the ESD diode.

**Congestion under the ESP32.** Six signals leave the bottom edge of the module: LED, SDA, SCL, data-ready, GPIO8 and BOOT. Three must travel right to the DAC and ADC, while the others drop straight down to pull-up resistors, and the 3.3 V line along the pull-ups blocked every path. The 2.55 mm gap was too narrow for the vias needed to cross. The fix was placement only: the pull-up row was re-ordered to match the module's pin order and moved down 1.524 mm, opening a 4.07 mm channel for the crossings, with no schematic change.

**I²C crossing between the DAC and ADC.** Both chips have SCL to the left of SDA with their pads facing the same way, so the two lines must cross once. SDA takes a bottom-layer hop between the two chips.

**Ground island inside the USB power loop.** After the pours, the ground pins of the ESD diode and the two CC resistors were cut off from the pour by the VBUS tracks around them. Two extra stitching vias tie them to the bottom pour.

## Grounding

- Solid ground pours on both layers.
- 27 stitching vias across open areas, each at least 0.85 mm from other copper.
- 5 vias inside the ESP32-C3's pad ring, tied to its centre ground pad.
- The bottom-layer ground under the TIA is bounded by the RE and CE jumpers; it connects to the rest of the pour through stitching vias and the gaps between the sensor-terminal pins.

## Mechanical and 3D review

![3D render](../images/board-3d.png)

Checked in the 3D view before ordering:

- USB-C opening reaches about 1 mm past the board edge; the power-switch slider about 2 mm.
- ESP32-C3 antenna overhangs the edge by about 5 mm (Espressif's preferred placement).
- Wire openings on the battery terminal (bottom edge) and sensor terminals (right edge) face outward.
- Pin-1 marks on the DAC, ADC, op-amps and ESD diode match the silkscreen dots.
- The Schottky diode's cathode band faces VSYS, as required for VBUS → VSYS.
