# GX-85

A Lattice ECP5 FPGA development board with DDR3L memory, Gigabit Ethernet, high-speed USB and three SYZYGY expansion ports, as a KiCad 10 project.

**GX-85 is a derivative of [ButterStick r1.0a](https://github.com/butterstick-fpga/butterstick-hardware) by Greg Davill (GsD).** The circuit and the layout are the upstream design. This repository ports the project to the KiCad 10 file format and repackages it as one self-standing project. [CHANGES.md](CHANGES.md) lists every modification. It is published under the same licence as the original, the CERN Open Hardware Licence v1.2.

This project is not affiliated with or endorsed by the original author. The upstream board is OSHWA certified (AU000016). That certification belongs to the original and does not extend to this derivative.

## The board

| | |
|---|---|
| FPGA | Lattice ECP5 LFE5UM5G-85F in caBGA-381 |
| Memory | 2 x DDR3L, 16 bit (MT41K64M16TW-107 in the schematic) |
| Flash | W25Q128JV, 128 Mbit QSPI |
| Ethernet | KSZ9031 Gigabit PHY on RGMII, RJ45 jack with magnetics |
| USB | USB3343 high-speed PHY on ULPI, USB-C receptacle |
| Expansion | 2 x SYZYGY standard port, 1 x SYZYGY transceiver port (TXR-4) |
| Storage | microSD socket |
| Clocks | 30 MHz and 25 MHz oscillators |
| User I/O | 7 RGB LEDs, 2 push buttons, JTAG header |
| Power | USB-C and a 2-pin external power header; TPS2121 power mux, LM74700 ideal-diode controller, 8 x TLV62569 buck converters, 2 x TLV75801 LDOs |
| PCB | 80 mm x 49 mm, 8 copper layers, 1.6 mm |
| Design size | 342 components, 349 nets, 18 schematic sheets in 16 files |

See the upstream repository for the build variants, photos and the history of the design.

## Files

| File | Contents |
|---|---|
| `gx85.kicad_pro` | Project settings: ERC and DRC severities, board minimums, default net class, bus aliases |
| `gx85.kicad_sch` | Root schematic. The other `*.kicad_sch` files are its sub-sheets |
| `gx85.kicad_pcb` | The board, fully routed |
| `gx85.kicad_dru` | Custom design rules: fabrication limits assumed for an 8-layer, 1 oz process |
| `CHANGES.md` | What was changed from the upstream files, and how the conversion was checked |
| `LICENSE` | CERN Open Hardware Licence v1.2 |

Sheet hierarchy:

```
gx85.kicad_sch
|- USB-PHY          usb-phy.kicad_sch
|- GIGABIT-0        fileEthernet.kicad_sch
|- sheetIO          fileIO.kicad_sch
|  `- IO-LEDS       IO-LEDS.kicad_sch
|- sheetFPGA        fileFPGA.kicad_sch
|- FPGA-MISC        FPGA-MISC.kicad_sch
|- FPGA-DDR3L       FPGA-DDR3L.kicad_sch
|- FPGA-SYZYGY0     FPGA-SYZGY0.kicad_sch
|- FPGA-SYZYGY1     FPGA-SYZGY1.kicad_sch
|- FPGA-5G          FPGA-5G.kicad_sch
|- Memory-DDR3L     memory-DDR3L.kicad_sch
|  |- DDR3L         DDR3L.kicad_sch
|  `- DDR3L1        DDR3L.kicad_sch
|- SYZYGY-0-STD     SyzygyStandard.kicad_sch
|- SYZYGY-1-STD     SyzygyStandard.kicad_sch
|- SYZYGY-2-TXR4    Syzygy-TXR4.kicad_sch
`- sheetPower       filePower.kicad_sch
```

## Opening the project

Open `gx85.kicad_pro` with KiCad 10.0 or newer.

All symbols and footprints are embedded in the schematic and board files, so the project opens and can be edited without extra libraries. The part libraries that the upstream project links to ([gsd-kicad-libs](https://github.com/gregdavill/gsd-kicad-libs) and [pretty-kicad-libs](https://github.com/esden/pretty-kicad-libs)) are not bundled. Until you add them, KiCad reports library-link warnings in ERC and DRC.

## Check status

Run with KiCad 10.0.6 on 2026-12-22, using the project file and rule file in this repository.

**Netlist.** 342 components, 349 nets. The netlist is identical to the one KiCad 10 produces from the unmodified upstream files: same references, values, footprints, net names and net members.

**Board against schematic.** 0 unconnected items and no net conflicts. The parity check lists 28 items, none of them electrical: 14 for artwork footprints (logos) that have no schematic symbol or share the placeholder reference `G***`, and 14 footprints whose Datasheet field is empty on the board.

**ERC.** 0 errors, 321 warnings.

| Count | Finding |
|---|---|
| 290 | Library links: symbol or footprint library not found, or symbol differs from the installed library |
| 17 | Power input pin not driven by a power output pin |
| 10 | Input pin not driven (pins of the Ethernet jack CON1) |
| 3 | Net joined to a bus it is not a member of (LED cathode nets on IO-LEDS) |
| 1 | Two names on one net (`ODT` and `DRAM_ODT`) |

**DRC.** 41 errors, 94 warnings.

| Count | Severity | Finding |
|---|---|---|
| 24 | error | Solder jumpers JP1 to JP3: clearance (10), solder mask bridge (12), shorted nets (2). These are normally-closed jumpers, and the copper bridge between the pads is intended |
| 12 | error | Via connected on one layer only, or not connected |
| 4 | error | Inner-layer zones 0.10 to 0.15 mm from a board-edge arc. `gx85.kicad_dru` asks for 0.2 mm |
| 1 | error | Track stub of 0.025 mm with an unconnected end |
| 56 | warning | Courtyards overlap |
| 20 | warning | Footprint library links |
| 16 | warning | Copper connection narrower than the minimum |
| 1 | warning | Copper sliver |
| 1 | warning | Silkscreen overlap |

The layout has not been changed to clear these findings. They are listed so that nobody has to rediscover them.

## Before you build one

The board artwork is unchanged from upstream, so the silkscreen still carries the upstream name and logos. If you manufacture this derivative, replace them with your own marking so that the boards are not taken for original ButterStick hardware.

The limits in `gx85.kicad_dru` are assumptions, not a fabricator's data. Check them against the capabilities of the manufacturer you use.

## Licence

Original design by Greg Davill (GsD), licensed under the CERN Open Hardware Licence v1.2. This derivative is distributed under the same licence. The full text is in [LICENSE](LICENSE). As the licence states, the documentation is provided "as is", without warranty of any kind.
