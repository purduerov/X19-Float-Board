# Rev F expansion headers

Rev F replaces the eight-position bench headers on Rev E with two six-position headers. Identify this board by the GPIO and SPI1 labels and six holes on each edge. Use the [2027-01-01F fabrication and assembly records](front-artwork.md).

## Wiring

Read from the front with USB at the top. Pin 1 is square and faces USB. Use 3.3 V logic.

| Pin | J9 · GPIO, left | J10 · SPI1, right |
|---|---|---|
| 1 | 3.3 V | 3.3 V |
| 2 | Ground | Ground |
| 3 | PB3 | PA15, chip select |
| 4 | PB6 | PA7, MOSI |
| 5 | PB7 | PA6, MISO |
| 6 | **5 V supply** | **PA5, clock** |

**Use a cable labelled for its board and reference.** J9 and J10 accept the same unkeyed six-way plug. Swapping them could put 5 V on a signal. The charger J9 reviewed on 31 December uses a third arrangement with ground on pin 6. A straight-through cable from Float J9 to that header would short 5 V to ground. Existing eight-pin harnesses also require rewiring.

The [STM32C542 data sheet, page 46](https://www.st.com/resource/en/datasheet/stm32c542cc.pdf#page=46) lists the SPI alternate functions. Select the functions in firmware. The [pump control pins](pump-interface.md) remain separate. Keep the ADC1 channel 6 remap for PB0 when measuring pump current.

## Why this layout

J9 moves its pin 1 down two pitches. Its PB6, PB7 and 5 V holes stay put. The 0.4 mm supply tap now joins the back 3.3 V trace directly. J10 retains pin 1 and its original PA7, PA6 and PA5 holes. PA15 moves from J9.3 to J10.3, and PB3 moves from J9.4 to J9.3. All 128 other footprints retain their locations.

| Measurement | Rev E | Rev F |
|---|---:|---:|
| Header positions in use | 12 of 16 | 12 of 12 |
| PA15 routed length | 30.22 mm | 47.96 mm |
| PB3 routed length | 29.34 mm | 27.75 mm |
| PA15 routing vias | 0 | 2 |
| 3.3 V routing vias | 10 | 9 |
| All routing vias | 188 | 189 |
| All plated holes including vias | 254 | 251 |

PA15 returns to the front layer before crossing the 12 V supply corridor. It stays outside the radio header row. The rear 12 V copper at TP3 matches the 31 December Rev E Gerber. The separate input pour at C27 gained about 0.0017 mm² on refill.

## Fit and purchasing

Use two [Harwin M20-9990646](https://www.harwin.com/products/M20-9990646) vertical through-hole headers per fully equipped Float. Each body is 15.24 mm long, 5.08 mm shorter than the eight-position part. The three-Float allocation is six [952-2270-ND](https://www.digikey.com/en/products/detail/harwin-inc/M20-9990646/3728234) in place of six 952-2271-ND. Surface omits both headers. Hand solder them only if needed for bench access.

## Checks before use

KiCad 10.0.1 reported zero DRC and ERC errors or warnings, zero opens and zero parity differences. The Gerber readback checked 81 named nets, 365 copper lands, 251 plated holes and eight nonplated holes. Both builds retain the previous paste artwork. The reference-plane check sampled PA15 and PB3 at 0.05 mm intervals and reported no void crossings.

Check existing expansion leads against the pin table. Verify SPI operation with the intended cable, peripheral and clock on the bench. Confirm installed clearance with the mating plug fitted.
