# Float input switch trial D

**Rev F retains the D battery circuit.** The following comparison covers D against Rev C at `2f0910f`. Use the [Rev F assembly guide](front-artwork.md) with the [E USB feed](usb-trial.md). The battery connector, switch cable, polarity and firmware signals are unchanged.

## Why this circuit

Closing J4 pulls the switch command low. R38 and C36 slow Q1 as the empty supply capacitors charge. Opening J4 lets R23 pull the gate back through D10. This shortens turn-off when the pump was drawing current. R37 helps the reverse-polarity switch Q2 stay off on a reversed input. Keep the pack fuse. This circuit has no current sensor or latch to interrupt a fault.

| Float site | Rev C | D, fit as one set |
| --- | --- | --- |
| Q1, Q2 | DMP3099LQ-7 | [SI2347DS-T1-GE3](https://www.digikey.com/en/products/detail/vishay-siliconix/SI2347DS-T1-GE3/4496222) |
| R23 | 100 kΩ, source to gate | RC0603FR-075K1P, 5.1 kΩ, source to J4.1 |
| R37 | 100 kΩ | RC0603FR-132K2P, 2.2 kΩ |
| R38 | 10 kΩ | RMCF0603FT100K, 100 kΩ |
| C36 | 100 nF | [CC0603KRX5R8BB105](https://www.yageogroup.com/download/specsheet/CC0603KRX5R8BB105#page=2), 1 µF, 25 V, gate to source across D8 |
| D10 | Absent | [BZT52C15-7-F](https://www.diodes.com/datasheet/download/BZT52Cxx.pdf#page=2), like D7 and D8 |

Leave all seven sites empty on Surface. At D10, **band to pad 1, toward TP10 and the lower edge**, on the Q1 gate. Pad 2 is on J4.1 (`SW_CMD_N`). Inspect this before power. The new command pull-up draws about 2.2 mA at 11.2 V while on. Both MOSFETs have gate 1, source 2 and drain 3. Check paste and joint wetting on the existing SOT-23 lands against the [Vishay drawing](https://www.vishay.com/docs/62827/si2347ds.pdf).

## What the simulation changes

For a discharged rail with J4 closing on an already connected 11.2 V pack model, the harness is 0.20 Ω and 0.5 µH. The model uses voltage-dependent capacitors and 120 mA above 4.5 V to represent logic. Pump, USB and charger are absent. Each record spans 50 ms with a 1 µs switch edge, 40 pF lead capacitance and 0.5 µs maximum time step.

| ngspice prediction | Rev C | D |
| --- | ---: | ---: |
| Peak battery current | 6.62 A | 0.70 A |
| Peak Q1 dissipation | 40.4 W | 2.78 W |
| Q1 positive energy after command | 4.56 mJ | 6.21 mJ |
| Time to 90% of battery voltage | 0.41 ms | 23.74 ms |

A longer ramp **increases the energy** in Q1 here. Check the measured drain voltage and current together against the [pulsed safe operating area](https://www.vishay.com/docs/62827/si2347ds.pdf#page=4), allowing for board temperature, repetitions and mounting. The [original 10 µs rating](https://www.diodes.com/datasheet/download/DMP3099LQ.pdf#page=2) cannot establish margin for the Rev C event. Neither the predicted peak nor the model establishes compliance.

The earlier parts-only trial at `d7b8ec5` still predicted 3.92 A. Increasing C36 alone on that trial to 1 µF left current above 10 mA for 112 ms in a separate synthetic 2 A turn-off case. D took 7.85 ms under the same assumptions. That case uses a falling load below 4.5 V and excludes motor energy.

An input-load sensitivity check paired three [TPS54202 undervoltage thresholds](https://www.ti.com/lit/ds/symlink/tps54202.pdf#page=5) with three assumed input current profiles and five battery conditions. The D input stayed above the selected falling threshold and reached 5.5 V within 1.32 ms of the rising threshold. The regulator’s typical soft start is 5 ms. This check has no model of the output control loop. Measure startup and check for repeated resets.

**A loose supply connection bypasses the intended start sequence.** If J5 briefly loses power with J4 closed, Q1 can still be on at reconnection. A 5 ms modeled break produced a larger return spike on D than on C. Keep J4 off during connection or fuse service, check latch engagement and support the battery wires. Do not reproduce this fault by pulling a live lead.

## D evidence and switch checkout

* KiCad 10.0.1 returned zero ERC and DRC errors, warnings, opens or schematic parity differences. The [artwork comparison](input-switch-artwork.json) shows all 187 vias, drills, outline, rear mask and Surface paste unchanged. Inner and rear copper differ in the J4 net attribute only. Check the new front copper, mask, both legends and Float stencil. Only R23 moved and D10 was added.
* Trial D used 288 Float and 163 Surface stencil flashes. E has 290 and 165 respectively. Match the stencil to the intended build. Do not use all-parts paste.
* First check continuity with power removed. Use a current-limited bench source, pump and charger disconnected, then check J4 command, both gates, VM, 5 V, 3.3 V and reset. Confirm a single clean logic start and shutdown. Characterize the actual fused pack, motor start, full load in water, stop, rail overshoot and temperature before use. With USB keeping logic alive, require a deliberate re-arm after a supply interruption. See [pump checks](pump-interface.md).
