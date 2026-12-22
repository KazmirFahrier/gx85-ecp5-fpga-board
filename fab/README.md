# GX-85 fabrication and assembly data

Generated with KiCad 10.0.6 from `gx85.kicad_pcb` and `gx85.kicad_sch` in this repository, on 2026-12-22.

These notes follow the fabrication notes of the upstream board, ButterStick r1.0a (`hardware/ButterStick_r1.0/Production/ButterStick-r1.0a-fab-notes.txt` in the [upstream repository](https://github.com/butterstick-fpga/butterstick-hardware)). The layout was designed for that process and built with it.

## Board specification

| Item | Requirement |
|---|---|
| Part number | GX-85, layout revision r1.0a |
| Outline | 80.0 mm x 49.0 mm, corners rounded with a 3.0 mm radius, routed |
| Copper layers | 8 |
| Finished thickness | 1.6 mm |
| Base material | High-Tg FR-4. The upstream production used Shengyi S1000-2 |
| Copper | 35 um (1 oz) on every layer |
| Smallest track and gap | 0.089 mm and 0.089 mm (3.5 mil) |
| Vias | Through vias only: 1151 vias, 0.2 mm drill, 0.40 or 0.45 mm pad |
| Via treatment | **All 0.2 mm holes filled, capped and plated over (via in pad).** The layout has vias inside component pads, including pads of the FPGA |
| Surface finish | ENIG |
| Solder mask | Both sides, vias covered. The upstream production used blue |
| Legend | White, both sides, high resolution |
| Impedance | Controlled to within 10 %, see below |
| Electrical test | 100 %. An IPC-D-356 netlist is included |

Solder mask openings are drawn 0.035 mm larger than the pads on each side. Paste apertures are drawn 0.015 mm smaller than the pads on each side. Both are the values of the upstream production data.

The fabricator's date code and marks can go on the legend of the bottom side.

## Stackup and impedance

| Layer | File | Use | Dielectric below the layer |
|---|---|---|---|
| 1 | `gx85-F_Cu.gtl` | Signal | 0.075 mm prepreg |
| 2 | `gx85-In1_Cu.g1` | Ground | 0.130 mm core |
| 3 | `gx85-In2_Cu.g2` | Signal | Prepreg as needed for 1.6 mm (0.297 mm nominal) |
| 4 | `gx85-In3_Cu.g3` | Power | Core as needed for 1.6 mm (0.297 mm nominal) |
| 5 | `gx85-In4_Cu.g4` | Ground | Prepreg as needed for 1.6 mm (0.297 mm nominal) |
| 6 | `gx85-In5_Cu.g5` | Signal | 0.130 mm core |
| 7 | `gx85-In6_Cu.g6` | Ground | 0.075 mm prepreg |
| 8 | `gx85-B_Cu.gbl` | Signal | |

Note the file extensions: KiCad numbers the inner-layer files `.g1` to `.g6`, so `.g1` is layer 2.

The 100 ohm differential pairs are 0.089 mm tracks with a 0.161 mm gap on layers 1, 3, 6 and 8. Layer 1 is referenced to layer 2, layer 3 to layers 2 and 4, layer 6 to layers 7 and 5, and layer 8 to layer 7. The fabricator should confirm this geometry on their own stackup.

## Files

| File | Content |
|---|---|
| `gx85-*_Cu.*` | The eight copper layers, see the table above |
| `gx85-F_Mask.gts`, `gx85-B_Mask.gbs` | Solder mask openings, top and bottom |
| `gx85-F_Paste.gtp`, `gx85-B_Paste.gbp` | Solder paste, top and bottom |
| `gx85-F_Silkscreen.gto`, `gx85-B_Silkscreen.gbo` | Legend, top and bottom, clipped at the mask openings |
| `gx85-Edge_Cuts.gm1` | Board outline |
| `gx85-PTH.drl`, `gx85-NPTH.drl` | Excellon drill files in mm, plated and non-plated |
| `gx85-PTH-drl_map.gbr`, `gx85-NPTH-drl_map.gbr` | Drill maps |
| `gx85-drill-report.txt` | Hole counts by size |
| `gx85-job.gbrjob` | Gerber job file: layer list, stackup, finish |
| `gx85.d356` | IPC-D-356 netlist for the electrical test |
| `gx85-bom.csv` | Bill of materials: the fitted parts with manufacturer part numbers |
| `gx85-top-pos.csv`, `gx85-bottom-pos.csv` | Component placement, top and bottom |

The Gerber files are RS-274X with X2 attributes, in mm. Gerber, drill and placement files share one origin, the top-left corner of the board outline. X runs to the right and Y upwards, so the board lies between X 0 to 80 and Y -49 to 0.

To order boards, send the Gerber, drill and job files together with this page.

## Holes

| Diameter | Plated | Count | Where |
|---|---|---|---|
| 0.20 mm | yes | 1155 | 1151 vias and the 4 thermal vias in the pad of U18. Filled, capped and plated over |
| 0.50 mm | yes | 16 | Stitching holes in the pads of the mounting holes H1 and H2 |
| 0.60 mm slot | yes | 4 | Shell tabs of the USB-C connector J1: two slots of 0.6 x 1.7 mm and two of 0.6 x 1.2 mm, routed |
| 0.80 mm | yes | 10 | Ethernet jack CON1 |
| 0.90 mm | yes | 10 | CON1 (4) and the JTAG header J6 (6) |
| 1.00 mm | yes | 2 | Power header J7 |
| 1.60 mm | yes | 2 | Shield tabs of CON1 |
| 3.20 mm | yes | 8 | Mounting holes H1 and H2, and the standoff holes of J3, J4 and J5 |
| 0.65 mm | no | 2 | Locating pegs of J1 |
| 0.95 mm | no | 4 | Locating pegs of J3 and J4 |
| 1.02 mm | no | 2 | Locating pegs of J5 |
| 3.25 mm | no | 2 | Locating pegs of CON1 |

## Assembly

- **BOM.** `gx85-bom.csv` has 57 lines for 306 fitted parts. Every line has a manufacturer part number.
- **Placement.** The two placement files list those 306 parts and the six fiducials: 119 rows for the top and 193 for the bottom. Coordinates are in mm from the origin given above, as seen from the top side for both files (the X of bottom-side parts is not mirrored). Rotations are as KiCad reports them.
- **Fiducials.** FID1 to FID3 on the top, FID4 to FID6 on the bottom, 0.75 mm copper in a 1.5 mm mask opening.
- **Not fitted.** R10, R11, R20, R21, R24 to R29, R46, R49 and R50 are marked "do not populate" and are in neither the BOM nor the placement files.
- **Fitted by hand if wanted.** The through-hole headers J6 (JTAG) and J7 (external power) are in neither the BOM nor the placement files.
- **No part.** The test points TP1 and TP5 to TP11, the solder jumpers JP1 to JP3 (closed by copper), the net tie NT1 and the mounting holes H1 and H2 are bare copper or holes.

The upstream project issued an engineering change notice for its 2021 production run, ECN 001, which replaced U18 (TPS2121RUXR) with a 0603 zero-ohm link (Yageo RC0603JR-130RL) soldered across its pads, because the part was hard to buy at the time. This BOM lists the part of the schematic, TPS2121RUXR.

## How this data was checked

- **Design rules.** KiCad 10.0.6 reports 0 errors, 0 unconnected items and no difference between board and schematic, with the zones refilled. The 78 warnings are listed in the [main README](../README.md).
- **Against the upstream production data.** Every file was compared with the Gerber, drill, BOM and placement files of the upstream r1.0a production run (`ButterStick_gerbers_2021-01-10_22-45-55.zip`), from which the original boards were built. The Gerber layers were compared as images at 40 pixels per mm, with two independent Gerber readers.

| Data | Result of the comparison |
|---|---|
| Outline | Identical |
| Legend, top and bottom | No difference larger than 0.05 mm |
| Solder mask and paste, top and bottom | No difference larger than 0.05 mm |
| Signal layers 3 and 6 | Identical apart from the removed vias |
| Outer copper layers 1 and 8 | Identical apart from the removed vias and stubs, and the clearance at two non-plated holes on layer 8 |
| Plane layers 2, 4, 5 and 7 | Differences are limited to the four items listed below |
| Plated holes | 1203 of the 1215 production holes, at the same positions and sizes. The 12 others are the removed vias |
| Slots and non-plated holes | Identical |
| Placement | All 312 rows have the position, rotation, side, value and package of the production files |
| BOM | The 306 parts have the value, footprint, manufacturer and part number of the production BOM |

## Differences from the upstream production data

1. **Twelve vias and seven short track stubs that connected nothing were removed.** The vias ended on one layer only. [CHANGES.md](../CHANGES.md) lists them.
2. **Plane copper stays 0.2 mm from the board edge.** In the production data it came within 0.08 to 0.14 mm.
3. **Copper stays 0.15 mm clear of the non-plated holes.** In the production data the clearance was 0.10 to 0.15 mm.
4. **The planes were refilled by KiCad 10.** The shapes of the splits between power areas under the FPGA differ slightly. No connection was added or removed.

Not a difference of the board, but of the files: the production files used the sheet coordinates, mirrored the X of bottom-side parts in the placement file, and listed the logos, the unfitted resistors and the two headers in the placement files.

No board has been manufactured from this exact file set.
