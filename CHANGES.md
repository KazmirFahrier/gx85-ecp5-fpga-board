# Changes from the upstream design

**Source.** <https://github.com/butterstick-fpga/butterstick-hardware>, directory `hardware/ButterStick_r1.0`, commit `0694ddfa9824a07f0c6c6981186e45f80187659c` (2023-09-19). Original design by Greg Davill (GsD), CERN Open Hardware Licence v1.2.

**Modified on 2026-12-22**, in two steps: the port to KiCad 10, and the clean-up for fabrication.

Not modified: the circuit, component values, footprints, placement, the routing of every connected net, the stack-up and the legend artwork.

## 1. Port to KiCad 10

1. **Project renamed.** `ButterStick.kicad_pro`, `ButterStick.kicad_sch` and `ButterStick.kicad_pcb` became `gx85.kicad_pro`, `gx85.kicad_sch` and `gx85.kicad_pcb`. The sub-sheet file names are unchanged.
2. **File format.** The 16 schematic files and the board were converted from the KiCad 6 format to the KiCad 10 format (schematic version 20260306, board version 20260206). KiCad 6 kept the reference designators, unit assignments and page numbers of the whole hierarchy in the root schematic. They were carried over into the sheet files: 588 symbol instances on 18 sheets. The 8 bus aliases moved from the root schematic to the project file.
3. **Title blocks.** In every sheet and in the board the title is now "GX-85", the company field is removed, and comments 3 and 4 carry the origin and the modification notice. Date, revision and the other comments are as upstream.
4. **Board net names.** 83 automatically named nets, on 175 pads, were renamed to the names KiCad 10 derives from the schematic, for example `Net-(J1-PadA5)` to `Net-(J1-CC1)`. This is what "Update PCB from Schematic" does.
5. **Project settings.** `gx85.kicad_pro` is a new KiCad 10 project file with ERC and DRC severities, board minimums and the default net class.
6. **Not carried over.** The empty, unused sheet file `TestPonts.kicad_sch`. The project library tables, which point at git submodules of the upstream repository. Everything outside `hardware/ButterStick_r1.0`: older revisions, documentation and mechanical files.

## 2. Clean-up for fabrication

### Board

7. **Twelve vias that connected on one layer only were removed**, with the stubs that led only to them. Positions are in mm on the KiCad sheet.

   | Net | Via at | Also removed |
   |---|---|---|
   | `/FPGA-MISC/ULIP_VDDIO` | (173.5, 95.0) | |
   | `/FPGA-MISC/USB0.RESET` | (133.9, 98.1), in pad C9 of U4 | |
   | `+2V5` | (144.3, 114.9), (144.675, 115.425), (145.2, 115.8) | |
   | `/PDM0` | (117.4, 121.8), in pad 2 of R75 | |
   | Unconnected ball V3 of U4 (INITN) | (129.1, 110.1) | 0.15 mm track on layer 1 |
   | Unconnected ball Y3 of U4 (DONE) | (129.1, 111.7) | 0.15 mm track on layer 1 |
   | Reserved pins 37 and 38 of J3 | (110.6, 112.5), (114.4, 112.5) | two 1.3 mm tracks on layer 1 |
   | Reserved pins 37 and 38 of J4 | (136.2, 84.3), (136.2, 88.1) | two 1.3 mm tracks on layer 1 |

   A 0.025 mm leftover segment of `/SYZYGY2.C2P_CLK_N` on layer 6 at (141.625, 111.8), lying inside other copper of the net, was removed as well. The board still has 0 unconnected items.
8. **Solder jumpers JP1 to JP3 declared as net ties.** Their two pads are bridged by copper on purpose. KiCad 10 needs the pads named as a net-tie group to accept that.
9. **Zones refilled by KiCad 10** under the rules of this project. Plane copper now stays 0.2 mm from the board edge and 0.15 mm from non-plated holes. Each zone keeps its own clearance (0.09 to 0.15 mm).
10. **One zone removed.** A `/sheetFPGA/VDDAUXA` zone on the bottom layer around (136.8, 108.1) filled to a 0.2 mm island that touched nothing. The production data of the original board has no copper there.
11. **Solder mask and paste settings restored.** Mask expansion 0.035 mm and paste clearance -0.015 mm, the values of the upstream production Gerbers. The upstream board file had both at 0.
12. **Footprint attributes.** The nine logo footprints are excluded from the placement files. The eight of them that have no symbol are also marked "not in schematic" and excluded from the BOM. The LEDs D1 to D7, the oscillator X1 and U18 are marked surface-mount. The unfitted parts are marked "do not populate". Fiducials and test points are excluded from the BOM, and the headers J6 and J7, which are not in the BOM, from the placement files.
13. **Footprint fields.** The Datasheet field of 14 footprints and the part number of 4 footprints were synchronised with the schematic.

### Schematic

14. **"Do not populate"** set on the 13 resistors whose value is `DNP`: R10, R11, R20, R21, R24 to R29, R46, R49 and R50.
15. **"Exclude from BOM"** set on the fiducials FID1 to FID6 and the test points TP1 and TP5 to TP11.
16. **Part number added** to the 22 uF capacitors C58, C59, C140 and C141: `CC0603MRX5R5BB226`, as in the upstream production BOM. The upstream schematic has no part number for them.

### Project

17. **Copper-to-hole clearance** set to 0.15 mm in the board setup. It was 0, which let the refilled planes reach the edge of the non-plated holes.
18. **Rule file reduced to two rules.** The earlier rule file repeated the board minimums as unconditional rules. An unconditional clearance rule takes priority over the clearances set on the zones, so a refill would have shrunk every plane clearance to the 0.089 mm minimum.
19. **Fabrication data added** in `fab/`.

## How the changes were checked

All checks were run with KiCad 10.0.6.

- The netlist exported from this project has the same 342 components, 349 nets and 1532 pin connections as the netlist exported from the unmodified upstream files, with the same references, values, footprints, sheet paths, net names and net members.
- ERC reports the same 321 findings, by type and count, for this project and for the unmodified upstream files.
- DRC with the zones refilled reports 0 errors, 0 unconnected items and no schematic parity issue. A second refill leaves the board file unchanged.
- When KiCad loads and saves each schematic file and the board again, the files come out byte for byte the same.
- The fabrication data was compared with the Gerber, drill, BOM and placement files of the upstream r1.0a production run. `fab/README.md` gives the result layer by layer.

## Note for anyone repeating the conversion

`kicad-cli sch upgrade` in KiCad 10.0.6 rewrote only the file named on the command line and did not carry over the KiCad 6 instance data or the bus aliases. A plain command-line upgrade of the upstream files therefore loses the reference designators of the sub-sheets. If you convert the upstream files yourself, compare the netlists before and after.
