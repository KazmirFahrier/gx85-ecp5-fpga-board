# Changes from the upstream design

**Source.** <https://github.com/butterstick-fpga/butterstick-hardware>, directory `hardware/ButterStick_r1.0`, commit `0694ddfa9824a07f0c6c6981186e45f80187659c` (2023-09-19). Original design by Greg Davill (GsD), CERN Open Hardware Licence v1.2.

**Modified by Kazmir Fahrier on 2026-12-22 and 2026-12-23**, in seven steps: the port to KiCad 10, the clean-up for fabrication, corrections after an independent audit (section 3), corrections after a second audit (section 4), corrections after a review of the documents (section 5), corrections to the root sheet and the documents (section 6), and the removal of the last logos, which made the board Rev B (section 7).

Not modified: the circuit, component values, footprints, placement and the stack-up. The routing of every connected net is unchanged apart from one via that was moved by 0.1 mm. The legend is unchanged apart from the marks (items 15, 25, 26, 49 and 50).

## 1. Port to KiCad 10

1. **Project renamed.** `ButterStick.kicad_pro`, `ButterStick.kicad_sch` and `ButterStick.kicad_pcb` became `gx85.kicad_pro`, `gx85.kicad_sch` and `gx85.kicad_pcb`. The sub-sheet file names are unchanged.
2. **File format.** The 16 schematic files and the board were converted from the KiCad 6 format to the KiCad 10 format (schematic version 20260306, board version 20260206). KiCad 6 kept the reference designators, unit assignments and page numbers of the whole hierarchy in the root schematic. They were carried over into the sheet files: 588 symbol instances on 18 sheets. The 8 bus aliases moved from the root schematic to the project file.
3. **Title blocks.** In every sheet and in the board the title is now "GX-85", the company field is removed, and comments 3 and 4 carry the origin and the modification notice. Date, revision and the other comments were left as upstream in this step. Item 28 changes them.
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
9. **One via moved by 0.1 mm.** The `+2V5` via at (134.9, 123.3) is now at (135.0, 123.3), and the three track segments on layer 8 that lead to it were adjusted. Its pad was 0.165 mm from the wall of a non-plated locating hole of J5 and is now 0.22 mm from it.
10. **Zones refilled by KiCad 10** under the rules of this project. Plane copper now stays 0.2 mm from the board edge, 0.25 mm from the non-plated holes and 0.20 mm or more from every via hole. Each zone keeps its own clearance (0.09 to 0.15 mm), with one exception: the clearance of the `P_1.35_DRAM` plane on layer 4 was widened from 0.09 to 0.10 mm.
11. **One zone removed.** A `/sheetFPGA/VDDAUXA` zone on the bottom layer around (136.8, 108.1) filled to a 0.2 mm island that touched nothing. The production data of the original board has no copper there.
12. **One rule area added** on layer 5 at (165.05, 105.175), 0.16 mm x 0.19 mm, which keeps zone fills out. Between two via clearance holes the ground fill ended in two tips joined by a neck 0.013 mm wide. The production data of the original board has the same neck. The rule area removes it.
13. **Solder mask and paste settings restored.** Mask expansion 0.035 mm and paste clearance -0.015 mm, the values of the upstream production Gerbers. The upstream board file had both at 0.
14. **Vias marked as filled and capped**, in the board setup and on each of the 1151 vias. KiCad 10 can record this treatment (IPC-4761 type VII); the upstream project stated it only in its fabrication notes. The Gerber and drill files are not affected.
15. **Outline of the logo fills set to zero width.** 32 filled polygons, in the two logos on layer 1 and its solder mask and in the name logo on both legends, had an outline 0.01 mm wide. They were plotted as a fill plus 0.01 mm strokes, which a fabricator's check reads as tracks 0.01 mm wide. The shapes change by 0.005 mm.
16. **Footprint attributes.** The nine logo footprints were excluded from the placement files (all of them were removed later, items 25 and 49). The eight of them that have no symbol were also marked "not in schematic" and excluded from the BOM. The LEDs D1 to D7, the oscillator X1 and U18 are marked surface-mount. The unfitted parts are marked "do not populate". Fiducials and test points are excluded from the BOM, and the headers J6 and J7, which are not in the BOM, from the placement files.
17. **Footprint fields.** The Datasheet field of 14 footprints and the part number of 4 footprints were synchronised with the schematic.

### Schematic

18. **"Do not populate"** set on the 13 resistors whose value is `DNP`: R10, R11, R20, R21, R24 to R29, R46, R49 and R50.
19. **"Exclude from BOM"** set on the fiducials FID1 to FID6 and the test points TP1 and TP5 to TP11.
20. **Part number added** to the 22 uF capacitors C58, C59, C140 and C141: `CC0603MRX5R5BB226`, as in the upstream production BOM. The upstream schematic has no part number for them.

### Project

21. **Copper-to-hole clearance** set to 0.15 mm in the board setup. It was 0, which let the refilled planes reach the edge of the non-plated holes.
22. **Rule file rewritten, four rules.** An annular ring of 0.1 mm on every plated hole, through vias only, and two clearances for the non-plated holes: 0.2 mm to any copper and 0.25 mm to zone fills. The earlier rule file repeated the board minimums as unconditional rules. An unconditional clearance rule takes priority over the clearances set on the zones, so a refill would have shrunk every plane clearance to the 0.089 mm minimum.
23. **Fabrication data added** in `fab/`: two archives ready to send, with their contents unpacked beside them.

## 3. Corrections after an audit, 2026-12-22

An independent audit of the published files found no defect in the circuit, the copper or the drill data. It found errors and gaps in the documents and in the assembly drawing, and that the board still carried the name and logos of the original. This step corrects both. The board is now **GX-85 Rev A, 2026-12-22**.

The circuit, the routing, the holes, the outline, the paste, the BOM and the placement are unchanged. Of the 23 Gerber, drill, netlist, job, BOM and placement files, 19 differ from the previous issue only in their date and revision lines. The four others differ at the marks and nowhere else: both legends, layer 1 copper and the top solder mask.

### Board and schematic

24. **18 references to 3D models removed** from `gx85.kicad_pcb`: J1 to J5, CON1, D1 to D7, SW1, SW2, U4, X1 and Y1. They were inherited from upstream and pointed at files in a home directory of the upstream author's computer, which are not in this repository. One more reference, `${KIPRJMOD}/3d/JD1-0001NL.step` at CON1, is relative to the project and names a file that is not here either. It was left in place.

25. **Upstream marks removed.** Positions are in mm on the KiCad sheet.

    | Mark | Object | Layer | Position |
    |---|---|---|---|
    | "ButterStick", name logo | footprint `logo_name` | top legend | (142.775, 93.775) |
    | "r1.0a" | text | top legend | (151.2, 93.35) |
    | Butter stick with the word "BUTTER" | footprint `logo` | top legend | (160.5, 91.8) |
    | "ButterStick", name logo | footprint `logo_name` | bottom legend | (145.325, 92.975) |
    | "r1.0" | text | bottom legend | (137.075, 92.2) |
    | Butter stick with the word "BUTTER" | footprint `logo` | bottom legend | (129.3, 92.525) |
    | "GsD" | footprint `gsd_logo_small` (LOGO1) | layer 1 copper and top solder mask | (184.1, 89.6) |
    | "2021-01-10" | text | layer 1 copper | (119.75, 82.85) |

    None of them had a symbol in the schematic. The open-hardware gear (LOGO2) and the three SYZYGY logos were kept in this step. Item 49 removes them.
26. **Marks of this board added** to both legends, 1.0 mm high or more with lines of 0.15 mm or more: "GX-85", "Rev A", "2026-12-22" and "Derived from ButterStick r1.0a by Greg Davill, CERN OHL v1.2". Nothing was added in copper.
27. **Zones refilled.** The refill changed nothing: all 52 zones and the rule area are identical to the previous ones, because layer 1 has no plane where the logo and the date were.
28. **Title blocks** of the board and of the 16 schematic files: revision A instead of r1.0a, date 2026-12-22 instead of 2021-01-10, and a new modification notice in comment 4. Comment 3, which names the original, its author and its licence, and all other fields are unchanged.

### Fabrication and assembly data, issue 3

29. **Fabrication notes.**
    - Added to section 5: the four holes of U18, which are to be made as vias, with their ring and their distance to the inner copper; the two places where holes are closer than 0.45 mm; the 0.20 mm pads of U3 and U18; the 0.087 mm neck in the +3V3 plane; the distance from legend to pad; the marks; the number of narrow mask webs.
    - The drill for the filled holes is now fixed at 0.20 mm. The earlier choice of up to 0.25 mm contradicted the stated ring and hole distances. For the same reason the controlled-impedance tracks may only be made wider, and only where gaps of 0.089 mm remain.
    - The difference between the board size, 80.0 x 49.0 mm, and the size in the job file, 80.1 x 49.1 mm, is explained: the job file adds the width of the outline line.
    - The smallest solder mask web outside the SOT-563 parts is given as 0.10 mm, not 0.08 mm.
30. **Fabrication drawing.** The hole tables under the two drill maps are set with separate rows and state the use of each size. In the earlier drawing the rows touched.
31. **Assembly drawing.** Pin 1 is marked on U3, U4, U18, D1 to D7 and X1, which were plain boxes before.
32. **Assembly notes.** A new section 6 explains the marks for pin 1 and polarity in the drawing and on the legend. The notes also mention the shell tabs of J1.

### Documents

33. **`README.md`.** The date and extent of the modifications; the headers J6 and J7, which are not fitted, and the input voltage; the two names of the port C supply; the DRC and ERC checks that are switched off; the four intended joints between nets; the marks on the board.
34. **`fab/README.md`.** The capability table has six more rows. It said that the board was tighter than the published limits in four rows. The number is twelve as drawn, and ten if the fabricator makes the solder mask openings the size of the pads (see items 37 and 42).

## 4. Corrections after a second audit, 2026-12-22

The second audit checked the result of section 3. The board stays **Rev A**: copper, solder mask, paste, legend, outline, holes, netlist, BOM and placement are unchanged. The 23 Gerber, drill, netlist, job, BOM and placement files differ from the previous issue in their date lines only.

35. **Board file.** The hidden property "Sheetfile" of 12 footprints (H1, H2, R1 to R3, FID1 to FID6 and LOGO2) named the root sheet of the upstream project, `ButterStick.kicad_sch`. It now names `gx85.kicad_sch`. These 12 lines are the only change in the design files.
36. **Fabrication notes, issue 4.** Added to section 5: the distance from solder mask openings to tracks, and the spacing of tracks of the same net. Section 6 says that the openings may be made as large as the pads. The three SYZYGY logos are named among the marks.
37. **`fab/README.md`.** The capability table has four more rows. In two of them, solder mask opening to track and spacing of tracks of the same net, the board is tighter than the published figure. That makes twelve such rows as drawn, and ten if the fabricator makes the solder mask openings the size of the pads. The two others, BGA pad and component hole to track, are met. The table says which published rows it leaves out, and the text says where the paste and outline files of the assembly archive are unpacked.
38. **Assembly drawing and notes, issue 4.** The headers J6 and J7, which are not fitted, are crossed out.
39. **`README.md`.** U2 and U5 added to the parts without a body in the 3D view; the number of rows; a sentence on the "GX-85" that a module in J4 hides.

## 5. Corrections after a review of the documents, 2026-12-22

The figures of the capability table were compared again with the fabricator's page, and the repository was read as a buyer would read it. The board stays **Rev A**. The 23 Gerber, drill, netlist, job, BOM and placement files differ from the previous issue in their date lines only.

40. **Title blocks.** Comment 4 of the board and of the 16 schematic files, the notice of modification, is shorter. The earlier text ran out of the frame. Nothing else changed in the design files.
41. **`fab/README.md`, ordering.** New rows for the stack-up and the via option, and a text for the remark field of the order form.
42. **`fab/README.md`, capability table, and fabrication notes, issue 5.** The two solder mask rows are met if the openings are made the size of the pads; the notes offer this for the narrow webs of the SOT-563 parts as well as removing them. The pad to track gap is given as 0.090 mm at 16 places outside the BGAs, not 0.089 mm at 18. The narrow mask distances are counted as 60 pairs of a pad and a neighbouring net; the earlier figure of 81 counted track segments. The row for pad holes says where it goes beyond the published wording.
43. **Assembly drawing and notes, issue 5.** Y1 is called a crystal, not an oscillator. Parts that are not fitted are grey, with a thin cross behind the name. The names of the test points no longer cover other parts, J2 has a closed outline, and the outlines of J3 to J5 are thin.
44. **`docs/` added:** the schematic as a PDF and pictures of both sides.
45. **`README.md`.** Status and advice for the order at the top, the crystal Y1, the origin of the sheet file names, and the name of the person who made the modifications.

## 6. Corrections to the root sheet and the documents, 2026-12-22

The board stays **Rev A** and the data issue stays 5: every file in `fab/fabrication`, `fab/assembly` and both archives is the one of section 5.

46. **`gx85.kicad_sch`.** On the root sheet the symbols that lay over the title block and its notice of modification were moved to the lower left: LOGO2, H1, H2 and FID1 to FID6. Only their positions changed.
47. **`docs/gx85-schematic.pdf`** plotted again, with the date of the plot and without the pop-up scripts.
48. **`README.md` and `fab/README.md`.** The status says that the board misses twelve published limits, some of them at many places, instead of "twelve places". The text below the capability table says that the row for pad holes is counted in a stricter reading.

## 7. Rev B: logos removed, 2026-12-23

By Kazmir Fahrier. The board is now **GX-85 Rev B, 2026-12-23**, data issue 6. **Rev B is electrically identical to Rev A.** All nets, parts, pads, tracks, vias, zones, holes, the outline, the paste, the BOM and the placement are unchanged.

49. **Four logos removed.** Positions are in mm on the KiCad sheet.

    | Logo | Object | Layer | Position |
    |---|---|---|---|
    | Open-hardware gear | footprint `oshw_small` (LOGO2) | layer 1 copper and top solder mask | (147.75, 119.5) |
    | SYZYGY, at J3 | footprint `syzygy_logo` | top legend | (118, 101) |
    | SYZYGY, at J4 | footprint `syzygy_logo` | top legend | (137.5, 91.525) |
    | SYZYGY, at J5 | footprint `syzygy_logo` | top legend | (140.275, 119.85) |

    The symbol of the gear, LOGO2, was removed from the root sheet. It had no pins. The names of the ports ("PORT A", "PORT B", "PORTC TXR4") are unchanged.
50. **Marking.** Both legends print "Rev B" and "2026-12-23" instead of "Rev A" and "2026-12-22". The title blocks of the board and of the 16 schematic files have revision B, the date 2026-12-23 and a notice of modification with both dates.
51. **Copper.** The only change is on layer 1: the gear, one piece of 2.58 mm2 without a net, is gone. A refill of the zones changed nothing, because layer 1 has no plane there.
52. **Fabrication and assembly data, issue 6,** generated again from the new board. Of the 23 Gerber, drill, netlist, job, BOM and placement files, 15 differ from issue 5 only in date and revision lines, and 4 (the netlist, the BOM and the two placement files) are identical to it. The four others differ at the places above and nowhere else: layer 1 copper, the top solder mask and the two legends.
53. **Documents, drawings and `docs/`** follow the new revision. The number of components is 341, because LOGO2 was counted before, and the warnings of ERC and DRC for the removed logos are gone.

54. **Data issue 7, 2026-12-23: texts only.** `fab/README.md`, both notes files and the drawings now name the 40 pads without a net, which the netlist lists as N/C, and say that the marking is a difference between Rev A and Rev B. The area of the gear (item 51) and the count of files (item 52) are corrected. The board, the schematic and all 23 data files are byte for byte those of issue 6.

## How the changes were checked

All checks were run with KiCad 10.0.6.

- The netlist exported from this project has the same 349 nets and 1532 pin connections as the netlist exported from the unmodified upstream files, and 341 of its 342 components (the logo symbol LOGO2, which has no pins, was removed), with the same references, values, footprints, sheet paths, net names and net members.
- ERC reports 319 findings for this project and 321 for the unmodified upstream files. The two others are library warnings of the logo symbol LOGO2. The rest is the same by type and count.
- DRC with the zones refilled reports 0 errors, 0 unconnected items and no schematic parity issue. A second refill leaves the board file unchanged.
- When KiCad loads and saves each schematic file and the board again, the files come out byte for byte the same.
- The nets rebuilt from the Gerber and drill files match the IPC-D-356 netlist, and the Gerber and drill files pass the checks a fabricator runs on incoming data.
- For sections 3 to 7, all fabrication files were exported again and compared with the published ones, line by line and, where they differ, as images. The netlist is the same apart from the title-block fields.
- The fabrication data was compared with the Gerber, drill, BOM and placement files of the upstream r1.0a production run.

`fab/README.md` gives the results of the checks on the fabrication data.

## Note for anyone repeating the conversion

`kicad-cli sch upgrade` in KiCad 10.0.6 rewrote only the file named on the command line and did not carry over the KiCad 6 instance data or the bus aliases. A plain command-line upgrade of the upstream files therefore loses the reference designators of the sub-sheets. If you convert the upstream files yourself, compare the netlists before and after.
