# GX-85

A Lattice ECP5 FPGA development board with DDR3L memory, Gigabit Ethernet, high-speed USB and three SYZYGY expansion ports, as a KiCad 10 project with fabrication data.

**GX-85 is a derivative of [ButterStick r1.0a](https://github.com/butterstick-fpga/butterstick-hardware) by Greg Davill (GsD).** The circuit and the layout are the upstream design. This repository ports the project to the KiCad 10 file format, cleans the board up for fabrication, and adds the fabrication and assembly files. [CHANGES.md](CHANGES.md) lists every modification. It is published under the same licence as the original, the CERN Open Hardware Licence v1.2.

This project is not affiliated with or endorsed by the original author. The upstream board is OSHWA certified (AU000016). That certification belongs to the original and does not extend to this derivative.

## The board

| | |
|---|---|
| FPGA | Lattice ECP5 LFE5UM5G-85F in caBGA-381 |
| Memory | 2 x DDR3L, 16 bit (MT41K64M16TW-107) |
| Flash | W25Q128JV, 128 Mbit QSPI |
| Ethernet | KSZ9031 Gigabit PHY on RGMII, RJ45 jack with magnetics |
| USB | USB3343 high-speed PHY on ULPI, USB-C receptacle |
| Expansion | 2 x SYZYGY standard port, 1 x SYZYGY transceiver port (TXR-4) |
| Storage | microSD socket |
| Clocks | 30 MHz and 25 MHz oscillators |
| User I/O | 7 RGB LEDs, 2 push buttons, JTAG header |
| Power | USB-C and a 2-pin external power header; TPS2121 power mux, LM74700 ideal-diode controller, 8 x TLV62569 buck converters, 2 x TLV75801 LDOs |
| PCB | 80 mm x 49 mm, 8 copper layers, 1.6 mm, 0.2 mm vias filled and capped (via in pad), ENIG |
| Design size | 342 components, 349 nets, 18 schematic sheets in 16 files |

See the upstream repository for the build variants, photos and the history of the design.

## Files

| File | Contents |
|---|---|
| `gx85.kicad_pro` | Project settings: ERC and DRC severities, board minimums, default net class, bus aliases |
| `gx85.kicad_sch` | Root schematic. The other `*.kicad_sch` files are its sub-sheets |
| `gx85.kicad_pcb` | The board, fully routed, zones filled |
| `gx85.kicad_dru` | Four custom design rules |
| `fab/` | Fabrication and assembly data, ready to send: two archives, their contents unpacked, and a [description](fab/README.md) |
| `CHANGES.md` | What was changed from the upstream files, and how the changes were checked |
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

## Fabrication status

**The fabrication data is ready to send.** Upload [`fab/gx85-fabrication.zip`](fab/gx85-fabrication.zip) to the fabricator and, for assembly, [`fab/gx85-assembly.zip`](fab/gx85-assembly.zip). The notes inside state every requirement and answer the usual engineering questions in advance. [fab/README.md](fab/README.md) lists the options to choose on the order form.

The board needs a fabricator that offers 8 layers, 0.089 mm (3.5 mil) tracks and gaps, 0.20 mm vias that are filled and capped, ENIG and controlled impedance.

The checks below were run with KiCad 10.0.6 on 2026-12-22, with the zones refilled.

**DRC.** 0 errors, 0 unconnected items, 77 warnings.

| Count | Warning |
|---|---|
| 56 | Courtyards overlap. The parts are placed closer than their library courtyards, as on the original board |
| 20 | Footprint library links (the upstream part libraries are not installed) |
| 1 | Legend clearance: the `+` label overlaps the outline of J1 |

**Board against schematic.** The parity check reports no differences.

**ERC.** 0 errors, 321 warnings.

| Count | Warning |
|---|---|
| 290 | Library links: symbol or footprint library not found, or symbol differs from the installed library |
| 17 | Power input pin not driven by a power output pin |
| 10 | Input pin not driven (pins of the Ethernet jack CON1) |
| 3 | Net joined to a bus it is not a member of (LED cathode nets on IO-LEDS) |
| 1 | Two names on one net (`ODT` and `DRAM_ODT`) |

**Netlist.** 342 components, 349 nets. The nets and components are identical to those KiCad 10 produces from the unmodified upstream files.

**Fabrication data.** Three checks, described in [fab/README.md](fab/README.md):

- The nets rebuilt from the Gerber and drill files alone match the IPC-D-356 netlist: 2764 test points on 349 nets, no net split and no two nets joined.
- The checks a fabricator runs on incoming data (gaps, copper width, annular rings, hole and edge clearances, solder mask, legend, paste) find nothing below the design minimums. Against the published capability table of a prototype fabricator the board is inside every limit except four, where it is slightly tighter than the published figure. All four are inherited from the upstream layout, which was built with them, and the fabrication notes name them as intended.
- Against the Gerber, drill, BOM and placement files of the upstream r1.0a production run, the data differs only where this project changed it on purpose.

**Impedance.** For the stackup in the fabrication notes, the IPC-2141 formulas give 97 to 102 ohm for the differential pairs on layers 1 and 8 and 98 to 105 ohm on layers 3 and 6, for a relative permittivity of 3.9 to 4.5. The target is 100 ohm, and the notes let the fabricator trim the track width on their material.

No board has been manufactured from this exact file set. The layout it derives from was, as ButterStick r1.0a.

## Marking

The legend carries the upstream name and logos, as on the original board. If you distribute boards made from this derivative, add your own marking so that they are not taken for original ButterStick hardware.

## Licence

Original design by Greg Davill (GsD), licensed under the CERN Open Hardware Licence v1.2. This derivative is distributed under the same licence. The full text is in [LICENSE](LICENSE). As the licence states, the documentation is provided "as is", without warranty of any kind.
