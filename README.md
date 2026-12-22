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
| `gx85.kicad_dru` | Two custom design rules |
| `fab/` | Fabrication and assembly data: Gerber and drill files, BOM, placement files, and the [fabrication notes](fab/README.md) |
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

The board passes the design rule check with no errors, and its fabrication data was compared, file by file, with the data the original boards were built from. **No board has been manufactured from this exact file set.**

Run with KiCad 10.0.6 on 2026-12-22, using the project file and rule file in this repository, with the zones refilled.

**DRC.** 0 errors, 0 unconnected items, 78 warnings.

| Count | Warning |
|---|---|
| 56 | Courtyards overlap. The parts are placed closer than their library courtyards, as on the original board |
| 20 | Footprint library links (the upstream part libraries are not installed) |
| 1 | A copper web 0.013 mm wide between two via clearance holes on layer 5, at (165.05, 105.18). The production data of the original board has the same web |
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

**Fabrication data.** The files in `fab/` were compared with the Gerber, drill, BOM and placement files of the upstream r1.0a production run. Outline, legend, solder mask, paste, slots and non-plated holes match. The copper differs only where this project changed it on purpose: twelve unconnected vias removed, plane copper pulled back to 0.2 mm from the board edge and 0.15 mm from non-plated holes, and the planes refilled by KiCad 10. [fab/README.md](fab/README.md) has the full comparison and the requirements for the fabricator.

## Before you order

- **The vias must be filled and capped.** The layout has 0.2 mm vias inside component pads, including pads of the FPGA. The fabrication notes say so; make sure your fabricator quotes for it.
- **The impedance needs the fabricator's confirmation.** The 100 ohm pair geometry is that of the upstream production stackup. Ask the fabricator to confirm it on theirs.
- **The legend carries the upstream name and logos**, as on the original board. If you distribute boards made from this derivative, add your own marking so that they are not taken for original ButterStick hardware.

## Licence

Original design by Greg Davill (GsD), licensed under the CERN Open Hardware Licence v1.2. This derivative is distributed under the same licence. The full text is in [LICENSE](LICENSE). As the licence states, the documentation is provided "as is", without warranty of any kind.
