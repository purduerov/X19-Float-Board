# Float pump interface for revisions B through F

**Use the Rev F parts list and start with one sample.** Rev F retains the [D switch](input-switch-trial.md), [damped USB input](usb-trial.md) and B motor interface. The [expansion headers](expansion-headers.md) changed. Check the [front artwork and digital revision](front-artwork.md). The pin and route comparison below was made on B against `4cc840f` with copper from `d8c1532`.

## Electrical decision

On the STM32C542CCT6 in LQFP48, the system bootloader can drive PA2 as USART2 TX or PA0 as UART4 TX after synchronizing on that serial interface. The old circuit put PA2 directly on U9 IN2 and PA0 on filtered current sense. A 2.2 kΩ pull-down cannot hold a bridge input low against an active output. The [ST ROM table, pp. 81–83](https://www.st.com/resource/en/application_note/an2606-stm32microcontroller-system-memory-boot-mode-stmicroelectronics.pdf#page=82) only lists PB0 as USART2 TX on smaller packages. It lists no PB1 or PB2 boot interface here. The DRV8251A stays in place.

| Function | Earlier LQFP48 pad | B revision | Board connection |
|---|---|---|---|
| Current sense | PA0, U2.10 | PB0, U2.18 | R42.2 and C35.1, ADC1_IN6 after remap |
| IN1 | PA1, U2.11 | PB1, U2.19 | TP14, R40.1, U9.3, AF3 TIM8_CH3N |
| IN2 | PA2, U2.12 | PB2, U2.20 | TP15, R41.1, U9.2, AF3 TIM8_CH4N |

PA0–PA2 remain disconnected. The [six-pin layout](expansion-headers.md) puts ground and PA15 on J10.2 and J10.3. J10.4/.5/.6 retain PA7/PA6/PA5. The radio pinout is unchanged. TP16 remains on raw IPROPI. J7.1 is OUT2 and J7.2 is OUT1.

The [STM32C542 datasheet, pp. 41 and 46](https://www.st.com/resource/en/datasheet/stm32c542cc.pdf#page=46) and [reference manual, p. 364](https://www.st.com/resource/en/reference_manual/rm0522-stm32c5-series-armbased-32bit-mcus-stmicroelectronics.pdf#page=364) apply to this package. Select PB0 with `SBS_PMCR.ADC1_IN6_REMAP` bit 2. The default ADC channel samples PA6 on J10.5. Check the polarity, idle state and output enable of the two complementary timer outputs. Keep [LSCO](https://www.st.com/resource/en/reference_manual/rm0522-stm32c5-series-armbased-32bit-mcus-stmicroelectronics.pdf#page=265) and [RTC_OUT2](https://www.st.com/resource/en/reference_manual/rm0522-stm32c5-series-armbased-32bit-mcus-stmicroelectronics.pdf#page=1555) off PB2. No firmware or option bytes have been changed.

## Routing comparison

J7.1 moved 46 mm to the right along the bottom edge to (173.50, 130.70) mm. U9, its local bypass and bulk capacitors, thermal holes and motor output pours moved with it. J5.1 remains at (181.50, 74.00) mm. J11.1 moved to (162.90, 111.00) mm and J11 rotated 180° to bring the light signal closer to PA4. J11.1 stays on 3.3 V. Use the pad numbers when mating the cable.

| Quantity | Earlier board | B revision |
|---|---:|---:|
| IN1 planar path | 45.41 mm | 28.70 mm |
| IN2 planar path | 42.57 mm | 31.46 mm |
| Light signal J11.2 to U2.14 | 44.14 mm | 14.48 mm |
| Filtered IPROPI, total track | 31.37 mm | 35.23 mm |
| 5 V total track | 175.56 mm | 145.51 mm |
| Non-ground vias | 60 | 58 |
| Switched feed R1.2 to U9.5 | 19.18 mV | 12.83 mV |
| Ground return J5.2 to U9.7 | 1.98 mV | 1.75 mV |

The two PWM inputs briefly cross under the expansion bus. Each uses two vias as before. The extra filtered sense length is a tradeoff. The path from C35 to PB0 stays on the front with no via. R42 faces the MCU. Check filtered noise alongside TP16 and winding current during switching. Two of the former expansion traces were removed, so the reduction in total signal length includes lost expansion connections.

The DC comparison uses the feed and return examples at 20 °C with 35 µm outer copper and assumed 20 µm plating. It uses 1.8 A at the bridge and 0.2 A at the buck, ideal pad contacts and triangular mesh pitches of 0.10 and 0.50 mm respectively. It excludes component drops, heating and transients. The 1.8 A stimulus is a comparison load. The calculated nominal chopping threshold is about 1.69 A. Pump current is unmeasured.

U5 stays beside its input capacitors. The [TPS54202 layout guidance](https://www.ti.com/lit/ds/symlink/tps54202.pdf#page=20) calls for a short, wide switch connection. A compact solid connection to L1 replaces a single useful thermal spoke. The reported switch pour area falls from 12.22 to 8.51 mm². At a 1 A connectivity stimulus the modeled U5.2–L1.1 drop falls from 1.35 to 0.73 mV. The J7 thermal reliefs remain for hand soldering. Inspect solder wetting and measure switching ripple on the assembled board.

## Verification and release holds

* On the B revision, KiCad 10.0.1 passed ERC, DRC, connectivity and schematic parity. The XML netlist comparison found the eight intentional pad changes. All 127 footprints retain their values and library identities. Zone refill, the explicit comparison to `4cc840f`, all 18 probe checks and the priority route plan passed. The feedback plot readback found the expected single tie at U5.1. Both stencil variants passed the project checks.
* **Keep J5 and J7 unplugged during first programming, ROM, reset and debug tests.** Use logic-only USB power. With external drivers isolated, scope TP14 and TP15 through startup, warm reset, watchdog, bootloader, HALT and wake. Both commands must remain inactive while disarmed. The [DRV8251A](https://www.ti.com/lit/ds/symlink/drv8251a.pdf#page=11) has no independent timed shutdown or fault output. The pin change addresses the documented ROM conflict only.
* Verify the J7 holder opening, mating travel and J11 harness on the physical assembly. The C-revision STEP shows the external connectors. Check the new D10 and R23 at J4 separately. A carrier study clears the seated plug after a deck relief and a 12 mm pump offset. The 37 mm withdrawal gauge still hits the pump with the carrier assembled. J5 and J7 still accept the same plug. Trace and label both harnesses before connecting power. Keep the charger isolated pending the owner's validation. Direct operation uses one fused pack at J5 with the SYS jumper removed.
* Check the finished holes, stencil and USB stackup. On C and D, verify U12 startup, reverse discharge and radio operation with C40 fitted. Check Q1 and Q2 turn-on stress, R45 solder joints, motor current, VM transients, temperatures and ADC settling on the bench before deployment.
