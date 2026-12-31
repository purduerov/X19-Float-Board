# X19 Float Board

The Purdue ROV X19 Float and Surface builds share the same four-layer PCB. **Rev F, 2027-01-01F** uses [six-pin GPIO and SPI1 headers](docs/expansion-headers.md). Check the [artwork and assembly guide](docs/front-artwork.md) before fitting parts. Use the [schematic](X19-Float-Board.kicad_sch) and [layout](X19-Float-Board.kicad_pcb) together.

## Review the design

- [Pump wiring and bench checks](docs/pump-interface.md) cover the PB1 and PB2 drive signals, PB0 current measurement and the J7 connector.
- [Battery input](docs/input-switch-trial.md) covers the switch circuit and component orientation. J5 takes either the charger SYS lead or the fused battery lead. Disconnect SYS before using the direct battery connection.
- [USB input](docs/usb-trial.md) covers the pulse-rated 1 Ω R52 and 2.2 µF C31 used on both builds. Surface uses USB power only.
- Check J8 seating, J7 cable access and J5 polarity on the first article. J5 and J7 accept the same plug. Label the harnesses before applying power.

## Open in KiCad 10

```sh
git clone --recurse-submodules https://github.com/purduerov/X19-Float-Board.git
cd X19-Float-Board
```

Launch with `LAUNCH_KICAD.bat` on Windows or `./LAUNCH_KICAD.sh` on macOS or Linux. The project uses the shared library in `libs/purdue-rov-kicad-lib` and board-specific parts in [CustomComponents](CustomComponents). The project rules are in [X19-Float-Board.kicad_dru](X19-Float-Board.kicad_dru).

The root sheet links [power](pwr.kicad_sch), [MCU](stm32.kicad_sch), [motor](Motor.kicad_sch), [sensors](sensor.kicad_sch), [telemetry](TELEM.kicad_sch) and [radio](rf.kicad_sch).

## Verify a checkout

```sh
kicad-cli sch erc --exit-code-violations -o erc_report.txt X19-Float-Board.kicad_sch
kicad-cli pcb drc --schematic-parity --exit-code-violations -o drc_report.txt X19-Float-Board.kicad_pcb
```

Keep J5 and J7 disconnected during first logic-only USB tests. Check pump control at reset and boot, USB transients and loaded motor current on the bench before assembling the batch.
