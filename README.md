# GX-85

A Lattice ECP5 FPGA development board with DDR3L memory, Gigabit Ethernet, high-speed USB and three SYZYGY expansion ports, as a KiCad 10 project with fabrication data.

**GX-85 is a derivative of [ButterStick r1.0a](https://github.com/butterstick-fpga/butterstick-hardware) by Greg Davill (GsD).** The circuit and the layout are the upstream design. This repository ports the project to the KiCad 10 file format, cleans the board up for fabrication, and adds the fabrication and assembly files. [CHANGES.md](CHANGES.md) lists every modification with its date. It is published under the same licence as the original, the CERN Open Hardware Licence v1.2.

**Status: ready to order, not yet built.** No board has been made from these files. As drawn, the board misses twelve of the limits a typical prototype fabricator publishes, some of them at many places, all taken over from the upstream layout. It misses ten if the fabricator makes the solder mask openings the size of the pads, which the notes allow. Order it as an advanced 8-layer service (0.089 mm track and gap, filled and capped 0.20 mm vias, controlled impedance), not as the cheapest one, and ask the fabricator to confirm sections 3 and 5 of `gx85-fab-notes.txt` before production. See [fab/README.md](fab/README.md#ordering).

![GX-85, top side](docs/gx85-top.png)

*Rendered from the board file in KiCad's standard colours; the order specifies a blue solder mask. Parts without a 3D model show bare pads. [Bottom side](docs/gx85-bottom.png), [schematic as PDF](docs/gx85-schematic.pdf).*

**Modified by Kazmir Fahrier on 2026-12-22 and 2026-12-23**, in seven steps: the port to KiCad 10; a clean-up of the board for fabrication, in which the copper was changed (12 vias and seven track stubs removed, one via moved by 0.1 mm, all planes refilled); a round of corrections after an audit, in which the upstream name and logos were taken off the board and replaced by its own name, revision and date; three rounds of corrections to the documents and drawings; and, on 2026-12-23, the removal of the last four logos, which made the board Rev B. The title blocks of the board and of every schematic sheet carry a short form of this notice.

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
| Clocks | 30 MHz oscillator (X1) and 25 MHz crystal (Y1) |
| User I/O | 7 RGB LEDs, 2 push buttons, JTAG header J6 (not fitted, see below) |
| Power | 5 V from USB-C or from the 2-pin header J7 (not fitted, see below); TPS2121 power mux, LM74700 ideal-diode controller, 8 x TLV62569 buck converters, 2 x TLV75801 LDOs |
| PCB | 80 mm x 49 mm, 8 copper layers, 1.6 mm, 0.2 mm vias filled and capped (via in pad), ENIG |
| Design size | 341 components, 349 nets, 18 schematic sheets in 16 files |

**Headers J6 and J7 are not fitted.** The holes are there, but the JTAG header J6 (1 x 6) and the external power header J7 (1 x 2), both 2.54 mm pitch, are not in the BOM or the placement files. Solder them in if you need them. The upstream documentation gives the input voltage as 5 V for both inputs ("USB-C 5V input", "Aux 5V power input", [README of ButterStick r1.0](https://github.com/butterstick-fpga/butterstick-hardware/blob/0694ddfa9824a07f0c6c6981186e45f80187659c/hardware/ButterStick_r1.0/README.md)). It gives no tolerance. The legend marks the two pins of J7 with `+` and `-`.

**Port C carries two names for its supply.** The top legend marks the I/O voltage of port C (J5) as `VIO3`, while the test point of the same supply on the bottom, TP11, is marked `VCCIO2`. Both mean the net `/SYZYGY2.VIO1`, which the closed jumper JP3 joins to TP11. Ports A and B are marked `VIO0` and `VIO1`, with the test points `VCCIO0` and `VCCIO1`. The mismatch comes from the upstream legend and was left as it is.

See the upstream repository for the build variants, photos and the history of the design.

## Files

| File | Contents |
|---|---|
| `gx85.kicad_pro` | Project settings: ERC and DRC severities, board minimums, default net class, bus aliases |
| `gx85.kicad_sch` | Root schematic. The other `*.kicad_sch` files are its sub-sheets |
| `gx85.kicad_pcb` | The board, fully routed, zones filled |
| `gx85.kicad_dru` | Four custom design rules |
| `fab/` | Fabrication and assembly data, ready to send: two archives, their contents unpacked, and a [description](fab/README.md) |
| `docs/` | The schematic as a [PDF](docs/gx85-schematic.pdf), pictures of the [top](docs/gx85-top.png) and the [bottom](docs/gx85-bottom.png) |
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

The sub-sheet file names, including the spelling `SYZGY`, are those of the upstream project.

## Opening the project

Open `gx85.kicad_pro` with KiCad 10.0 or newer.

All symbols and footprints are embedded in the schematic and board files, so the project opens and can be edited without extra libraries. The part libraries that the upstream project links to ([gsd-kicad-libs](https://github.com/gregdavill/gsd-kicad-libs) and [pretty-kicad-libs](https://github.com/esden/pretty-kicad-libs)) are not bundled. Until you add them, KiCad reports library-link warnings in ERC and DRC.

The 3D view shows no body for 17 parts. The models of U4, J1 to J5, CON1, D1 to D7 and X1 are files of the upstream author's own library, which are not in this repository. U2 and U5 refer to models of the KiCad library (`QFN-48-1EP_7x7mm_P0.5mm_EP5.45x5.45mm` and `SOIJ-8_5.3x5.3mm_P1.27mm`) that KiCad 10.0.6 does not contain.

## Fabrication status

**The fabrication data is ready to send.** Upload [`fab/gx85-fabrication.zip`](fab/gx85-fabrication.zip) to the fabricator and, for assembly, [`fab/gx85-assembly.zip`](fab/gx85-assembly.zip). The notes inside state every requirement and answer the usual engineering questions in advance. [fab/README.md](fab/README.md) lists the options to choose on the order form.

The board needs a fabricator that offers 8 layers, 0.089 mm (3.5 mil) tracks and gaps, 0.20 mm vias that are filled and capped, ENIG and controlled impedance.

The checks below were run with KiCad 10.0.6 on 2026-12-23, with the zones refilled.

**DRC.** 0 errors, 0 unconnected items, 75 warnings.

| Count | Warning |
|---|---|
| 56 | Courtyards overlap. The parts are placed closer than their library courtyards, as on the original board |
| 18 | Footprint library links (the upstream part libraries are not installed) |
| 1 | Legend clearance: the `+` label overlaps the outline of J1 |

**Checks that are switched off.** Six DRC checks are set to "ignore" in the project. Set to "warning", they report this:

| Check | Reports | Why it hides no fabrication fault |
|---|---|---|
| Footprint differs from the library | 199, where KiCad stops counting | It compares the footprints in the board with the libraries installed on your computer. The fabrication data comes from the board alone |
| Footprint without a courtyard | 7: U4, J2, J3, J4, J5, CON1 and X1 | A courtyard is a placement aid and is not in the fabrication data. **For these seven parts KiCad does not check whether a neighbour is too close.** Their placement is the upstream one |
| Footprint type | 5: J1, J3, J4, J5 and U18 | These surface-mount parts also have plated holes. The type only sorts the placement files |
| Plated hole inside a courtyard | 4: the holes of U18 | U18 is on the bottom, and the capacitor C165 lies above its holes on the top. The holes are filled, capped and plated flat, so no part has to avoid them |
| Non-plated hole inside a courtyard | 0 | |
| Footprint filter of the symbol | 9: J2, Y1 and D1 to D7 | It compares a name pattern in the symbol with the name of the footprint |

ERC ignores three checks. Switched on, one of them reports: 9 junctions where four wires meet, which is a drawing style. The checks for footprint filters and simulation models report nothing.

**Board against schematic.** The parity check reports no differences.

**ERC.** 0 errors, 319 warnings.

| Count | Warning |
|---|---|
| 288 | Library links: symbol or footprint library not found, or symbol differs from the installed library |
| 17 | Power input pin not driven by a power output pin |
| 10 | Input pin not driven (pins of the Ethernet jack CON1) |
| 3 | Net joined to a bus it is not a member of (LED cathode nets on IO-LEDS) |
| 1 | Two names on one net (`ODT` and `DRAM_ODT`) |

**Netlist.** 341 components, 349 nets. The nets and components are identical to those KiCad 10 produces from the unmodified upstream files, apart from one symbol without pins, the open-hardware logo LOGO2, which was removed.

**Fabrication data.** Three checks, described in [fab/README.md](fab/README.md):

- The nets rebuilt from the Gerber and drill files alone match the IPC-D-356 netlist: 2764 test points on 349 nets, no net split, and no two nets joined apart from the four joints the schematic intends (the closed solder jumpers JP1 to JP3 and the net tie NT1).
- The checks a fabricator runs on incoming data (gaps, copper width, annular rings, hole and edge clearances, solder mask, legend, paste) find no error. Against the published capability table of a prototype fabricator the board, as drawn, is tighter than the published figure in **twelve rows**: hole wall to track, pad to track, spacing of tracks of the same net, SMD pad gap, SMD pad width, solder mask web, solder mask opening to track, legend size, legend to pad, and three figures of holes in pads, mainly the four small holes of U18. If the fabricator makes the solder mask openings the size of the pads, the two solder mask rows are met and ten rows remain. All twelve come from the upstream layout, which was built with them. [fab/README.md](fab/README.md#against-a-published-capability-table) gives the figure and the count for each, and the fabrication notes name them as intended.
- Against the Gerber, drill, BOM and placement files of the upstream r1.0a production run, the data differs only where this project changed it on purpose.

**Impedance.** For the stackup in the fabrication notes, the IPC-2141 formulas give 97 to 102 ohm for the differential pairs on layers 1 and 8 and 98 to 105 ohm on layers 3 and 6, for a relative permittivity of 3.9 to 4.5. The target is 100 ohm, and the notes let the fabricator trim the dielectrics, and widen the tracks within limits, on their material.

No board has been manufactured from this exact file set. The layout it derives from was, as ButterStick r1.0a.

## Marking

The board carries its own name and revision, and names its origin. The same text is printed in the legend on both sides:

> GX-85\
> Rev B\
> 2026-12-23\
> Derived from ButterStick r1.0a by Greg Davill, CERN OHL v1.2

On the top the last line is one line, above U4. On the bottom it is set in two lines. A module plugged into J4 hides the "GX-85" on the top; the bottom side carries the same marks. The title blocks of the board and of all 16 schematic files give the same revision (B) and date.

**Removed from the board**, because the licence allows the names and logos of the original author only where its notices need them (section 6.2): the name logo "ButterStick", the revisions "r1.0a" (top) and "r1.0" (bottom) and the drawing of a butter stick on both sides of the legend; the logo "GsD" on layer 1 with its solder mask openings; and the date "2021-01-10" in the copper of layer 1. [CHANGES.md](CHANGES.md) gives the positions.

**Removed in Rev B:** the open-hardware gear, which was in the copper of layer 1 with solder mask openings, and the three SYZYGY logos in the top legend beside J3, J4 and J5. **Rev B differs from Rev A in nothing else than these four logos and the marking. The two are electrically identical**: the same nets, parts, pads, tracks, vias, planes and holes. No logo is left on the board.

## Licence

Original design by Greg Davill (GsD), licensed under the CERN Open Hardware Licence v1.2. This derivative is distributed under the same licence. The full text is in [LICENSE](LICENSE). As the licence states, the documentation is provided "as is", without warranty of any kind.
