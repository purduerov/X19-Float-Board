# USB power on revision E

**Start with one engineering sample.** Use the [2026-12-31E artwork and matching stencils](front-artwork.md). The digital revision is on the assembly records. E keeps [trial D’s battery switch](input-switch-trial.md), connectors, radio header and pump pin map. Both Float and Surface use the USB changes below. Use a matched E board, parts list and variant stencil.

## Two parts to check

| Part | Fit on E | Inspect |
| --- | --- | --- |
| R52 | 1 Ω, 0805 [CRCW08051R00FKEAHP](https://www.vishay.com/docs/20043/crcwhpe3.pdf), [541-1.00TCT-ND](https://www.digikey.com/en/products/detail/vishay-dale/CRCW08051R00FKEAHP/2222318) | Check the HP suffix and both joints. A jumper bypasses the damping. |
| C31 | 2.2 µF, 0603 [CC0603KRX5R8BB225](https://yageogroup.com/download/specsheet/CC0603KRX5R8BB225) | Same as C1, C2 and C23. C38 remains 1 µF at U7. |

J6 VBUS and U11.5/U14.5 stay together on `/stm32/USB_RAW`. R52.1 sits on that net. R52.2 feeds C31, the PA10 divider R32/R31, C38, the PR1 divider R26/R24 and U7 VIN1 and MODE. This places both sense paths behind the resistor. The [D to E comparison](usb-geometry.json) found no movement of the 129 existing parts and no changes to data or CC tracks. A new 0.30 mm drill at (140.2, 81.06) mm connects to the rear supply route. Review the new pours and solder mask with the E artwork.

## What to expect

A charged 5 V lead can ring against the ceramic input capacitors. [TI](https://www.ti.com/lit/ds/symlink/tps2116.pdf#page=4) specifies 5.5 V recommended maximum and 6 V absolute on U7 VIN1. The [Panjit array](https://www.panjit.com.tw/upload/datasheet/PE1605C4A6-AU.pdf#page=2) does not guarantee a pin 5 clamp below that voltage. In a passive model with no clamps, a 120 µF source, 0.25 Ω and 0.50 µH total lead loop and 0.10 µs edge, C38 peaks at 7.39 V on the original network versus 4.88 V on E. The same model with a stiff 200 µs rise to 5 V gives 5.01 V versus 5.00 V. The first comparison includes reservoir droop. Neither models source recovery, contact bounce, chip startup, load or an actual host.

At 5.5 V the most inductive stress case still reaches 5.77 V on E. R52 leaves both protection arrays upstream. Their raw voltage needs a separate check. The simulated peak resistor power is 20 W and peak pulse energy is 44 µJ across the sweep. Check single and repeated pulses against the [Vishay curves](https://www.vishay.com/docs/20043/crcwhpe3.pdf#page=5) at the actual temperature.

The cost is DC drop. The upper PR1 crossing is about 4.213 V with the [U7 limits](https://www.ti.com/lit/ds/symlink/tps2116.pdf#page=6) and divider tolerances. Allowing 1.05 Ω for R52 plus 68 mΩ for hot copper and return gives these **minimum loaded J6 readings for selection**, before ripple and transient margin.

| Load | Minimum J6 | Margin if J6 reads 4.40 V |
| ---: | ---: | ---: |
| 60 mA | 4.281 V | 120 mV |
| 100 mA | 4.325 V | 75 mV |
| 150 mA | 4.381 V | 19 mV |
| 200 mA | 4.437 V | −37 mV |

The 150 and 200 mA rows illustrate load sensitivity. Require a configured source that permits the current before radio TX. Surface has no backup at VIN2. Verify actual VIN1 selection on Float, as PA10 only reports USB presence.

## First sample

1. Disconnect J5, J7, charger, debugger and optional loads. Check R52 resistance and the connections above with power off. Characterize any live-insertion test first on a passive replica. Start the assembled board on a known controlled 5 V source with current limiting.
2. Use short probe returns. Record J6 VBUS, C31.1, C38.1 at U7, PA10, TP4, TP5 and reset over repeated starts and both cable orientations. Check the first microseconds and the later logic startup separately. Record the voltage, current and cable under receive load before trying a transmit burst. Stop on overshoot, reset, source cycling or heating.
3. Measure J6 current for ≥100 ms after attach and the first event at ≥1 MS/s. Use [USBET20](https://www.usb.org/document-library/usbet20) for [inrush assessment](https://compliance.usb.org/index.asp?UpdateFile=Electrical). The passive model covers only the first charge region. Verify boot, enumeration, suspend and rapid reconnect separately.
4. With J7 still removed, perform the [pump and switch checks](pump-interface.md) before applying battery power. Use only a limited bench source for the initial two-supply transfer test.

## Reproduction checks

KiCad 10.0.1 reported 130 components, zero pending sync operations, zero ERC or DRC findings and no opens. The protection plan covers 559 tracks/vias on 48 nets and 17 zones. The four plotted copper layers and drills recovered 85 named nets, 369 copper lands, 188 routed vias and four plated USB slots. See the [checkout checks](../README.md#verify-a-checkout).

Float fits 106 references with 290 front stencil apertures. Surface fits 49 with 165 apertures. Both require R52. Use the variant stencil. Do not use all-parts paste or the C and D purchasing files for E.
