# Front artwork and assembly identification

Identify Rev F by six holes each at J9 and J10. The front labels read GPIO and SPI1. The Purdue P sits by TP1 and the Purdue ROV crest sits between J2 and R31. The lower edge reads `X19 FLOAT`, `Co-made by Matthew Wang and Aman Katyal` and `Lead: Aman Katyal`. The rear has no printed legend. Use the digital release ID **2027-01-01F** on bags, stencils and assembly records. There is no revision or build variant printed on the PCB.

Use the Rev F board and the top stencil for the chosen build. The two paste patterns are unchanged from 2026-12-31E. Earlier Rev E stencils have different USB power and ground apertures. Check the [header pinout](expansion-headers.md) before using an existing lead.

| Build | Fitted references | Top stencil openings | Power |
| --- | ---: | ---: | --- |
| Float | 106 | 290 | J5 takes the charger SYS lead or a fused battery lead, one at a time |
| Surface | 49 | 165 | USB only. Leave J5 and J7 unpopulated |

Mark each assembled unit with its build. Verify the stencil name before applying paste. J5 power and J7 pump accept the same plug. Identify both ends of the cables before connection.

## J6 clearance

The four USB power and ground lands retain their original width and horizontal position. Their centres move 0.045 mm away from the two locating holes. The updated pads are 0.5842 × 1.15 mm with rounded corners. The connector, holes, slots and routes stay in place. Inspect the seating, solder coverage and all four shell stakes on the first unit using the [USB4105 drawing](https://gct.co/files/drawings/usb4105.pdf).

| Feature | Nominal gap |
| --- | ---: |
| J6 ground lands to locating hole | 0.265 mm |
| J6 VBUS lands to locating hole | 0.286 mm |
| VBUS to adjacent CC land | 0.206 mm |

The nearest plotted copper to either locator is a zone at approximately 0.2505 mm. The project minimum is 0.25 mm. The front and back legend plots use mask subtraction. The back has clear mask flashes and zero ink objects.

The checked four-layer export contains 81 named nets, 365 copper lands, 251 plated holes and 8 unplated holes. KiCad reports zero ERC and DRC findings, zero open connections and agreement between schematic and board. These checks cover the design files. Dry-fit J8, inspect the USB joints and complete the [USB](usb-trial.md) and [pump](pump-interface.md) tests on one assembly before building the rest.
