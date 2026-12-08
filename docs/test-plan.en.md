# Test plan — v1.0

[Português](plano-de-testes.md) · [English project overview](../README.en.md)

1. With the battery disconnected and capacitors discharged, identify the intermediate connector of the purple TXD wire on the MC20 under repair by continuity; compare with the working unit. Restore the appropriate terminal and insulation. Do not energize a water-damaged controller.
2. On the working unit, identify the ground reference and measure TXD at rest, in the three gears and with the wheel safely suspended. Use instruments suitable for the vehicle voltage and appropriately isolated oscilloscope measurements. Record levels, waveforms, timing and data. A multimeter alone does not establish the protocol.
3. Compare with the JRAHK One-Line output without joining outputs. Verify compatible levels, reference, direction and protocol before any connection.
4. Investigate K1/K2 using the gear selector on the working unit; investigate F3, C and A3 by harness tracing and controlled functional changes. Do not inject voltage into unknown pins.
5. Identify both brake levers' supply and signal and the brake-light circuit. Confirm Low Brake logic using documentation and measurements; never apply 12 V to the low-level input. If necessary, have a qualified professional design a suitable isolated interface.
6. Validate traction cutoff by each brake lever separately, with the wheel safely suspended. Verify BMS compatibility before testing any regeneration. Do not operate on public roads until safety tests are completed.

## Measurement log

| Unit | Pin/wire | State | Voltage | Frequency/waveform | Result |
|---|---|---|---|---|---|
| Working MC20 | Purple TXD | At rest | — | — | Pending |
| Working MC20 | Purple TXD | Gears 1/2/3 | — | — | Pending |
| Working MC20 | Purple TXD | Wheel turning | — | — | Pending |
| JRAHK | Candidate One-Line | Rest/gears/rotation | — | — | Pending |

See the [current English overview](../README.en.md) for the December 3 F3 findings and later validation status. This historical test plan is not approval to modify safety systems.
