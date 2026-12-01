# Simulation files

[← Back to README](../README.md)

LTspice models of the LEWNIS v1 analog front end. Method and full results are in [docs/simulation.md](../docs/simulation.md).

| File | Test | Analysis | Dummy sensor | Status |
| --- | --- | --- | --- | --- |
| `potentiostat_dc_sweep.asc` | 2. Measurement range | `.dc Vdac .2 3.1 5m` | 1 kΩ CE–RE, 47 kΩ RE–WE | ✅ Passed |
| `potentiostat_bandwidth.asc` | 3. Bandwidth | `.ac dec 50 1 1Meg` | 1 kΩ CE–RE, 100 kΩ RE–WE | ✅ Passed |
| `potentiostat_step.asc` | 4. Step stability | `.tran 0 60m 0 1u` | Randles model of the electrode | ✅ Passed |

Test 1 (DC operating point) uses `potentiostat_dc_sweep.asc` with the RE–WE resistor set to 100k and the `.dc` directive replaced by `.op`.

**To run:** open a file in LTspice (free from Analog Devices) and press Run. The op-amps use LTspice's built-in UniversalOpAmp2 with MCP6002 datasheet parameters, so no extra model files are needed.
