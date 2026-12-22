# GX-85 fabrication and assembly data

Data issue 2, generated on 2026-12-22 with KiCad 10.0.6 from `gx85.kicad_pcb` and `gx85.kicad_sch` in this repository.

## Ordering

**Bare boards.** Upload [`gx85-fabrication.zip`](gx85-fabrication.zip) as it is. It holds the Gerber and drill files, the netlist, and the fabrication notes as text and as a drawing. The notes state every requirement and answer the usual engineering questions in advance.

On the order form, choose:

| Option | Value |
|---|---|
| Layers | 8 |
| Size | 80 mm x 49 mm |
| Thickness | 1.6 mm |
| Material | FR-4, Tg 170 |
| Copper | 1 oz outer, 1 oz inner |
| Smallest track and gap | 0.089 mm (3.5 mil) |
| Smallest hole | 0.2 mm |
| Via process | Epoxy filled and capped (via in pad) |
| Surface finish | ENIG |
| Solder mask, legend | Blue, white |
| Impedance control | Yes. The table is in the notes |
| Electrical test | 100 % |

If the form has a remark field, write "See gx85-fab-notes.txt in the archive".

**Assembly.** Send [`gx85-assembly.zip`](gx85-assembly.zip) as well. It holds the BOM, the placement files, the paste layers, the assembly drawing and the assembly notes.

The fabricator must offer 8 layers, 0.089 mm tracks and gaps, 0.20 mm vias that are filled and capped, and controlled impedance. That is an advanced service at most prototype fabricators, not the cheapest one.

## Contents

The two folders hold the files of the two archives, unpacked.

| Path | Content |
|---|---|
| `fabrication/gx85-*_Cu.*` | The eight copper layers. `.gtl` is layer 1, `.g1` to `.g6` are layers 2 to 7, `.gbl` is layer 8 |
| `fabrication/gx85-*_Mask.*`, `gx85-*_Silkscreen.*`, `gx85-*_Paste.*` | Solder mask openings, legend and paste, top and bottom |
| `fabrication/gx85-Edge_Cuts.gm1` | Board outline |
| `fabrication/gx85-PTH.drl`, `gx85-NPTH.drl` | Plated and non-plated holes |
| `fabrication/gx85-drill-report.txt` | Hole counts by size |
| `fabrication/gx85.d356` | IPC-D-356 netlist for the electrical test |
| `fabrication/gx85-job.gbrjob` | Gerber job file: layer list and stackup |
| `fabrication/gx85-fab-notes.txt` | **Fabrication notes**: requirements, stackup, impedance, holes, answers to the usual questions |
| `fabrication/gx85-fab-drawing.pdf` | The notes and the drill maps as a drawing |
| `assembly/gx85-bom.csv` | Bill of materials: 57 lines, 306 parts, each with a manufacturer part number |
| `assembly/gx85-top-pos.csv`, `gx85-bottom-pos.csv` | Component placement |
| `assembly/gx85-assembly-notes.txt` | Assembly notes |
| `assembly/gx85-assembly-drawing.pdf` | Reference designators, top and bottom, and the notes |

The Gerber files are RS-274X in mm. Their attributes are written as comments, so the files hold no X2 commands and load in any CAM system. Slots are G85 commands in the drill file. Gerber, drill and placement files share one origin, the top left corner of the board.

## How the data was checked

**1. Design rules.** KiCad 10.0.6 with the zones refilled: 0 errors, 0 unconnected items, no difference between board and schematic. A second refill leaves the board file unchanged. The 77 warnings are listed in the [main README](../README.md).

**2. The Gerber files carry the netlist.** The nets were rebuilt from the eight copper Gerber files and the plated drill file alone, with a Gerber reader that is independent of KiCad, and compared with the IPC-D-356 netlist: 2764 test points on 349 nets.

- No net is split. Every plated hole has copper on all eight layers.
- No two nets are joined, apart from the four joints the schematic intends: the solder jumpers JP1 to JP3, closed in copper, and the net tie NT1.
- Copper that belongs to no net: the two logos and the date on layer 1.

**3. Checks a fabricator runs on incoming data**, made on the Gerber and drill files at 0.01 mm per pixel. The design value follows in brackets where the method resolves less than the design.

| Check | Result |
|---|---|
| Gap between different nets | None under 0.065 mm (design minimum 0.089 mm; the method resolves 0.02 mm) |
| Copper width | Nothing narrower than 0.07 mm. No stroke thinner than 0.089 mm in the copper files |
| Annular ring | 0.09 mm or more on every plated hole, on all eight layers (design 0.10 mm) |
| Hole wall to copper of another net | 0.18 mm or more (design 0.19 mm) |
| Non-plated hole to copper | 0.19 mm or more (design 0.20 mm) |
| Hole to hole, wall to wall | 0.30 mm or more |
| Copper to board edge | None closer than 0.19 mm (design 0.20 mm) |
| Solder mask | No opening exposes two nets. The only webs under 0.09 mm are the 32 between the pads of the eight SOT-563 regulators |
| Legend | No legend on a mask opening or outside the board. No line thinner than 0.12 mm |
| Paste | Every aperture lies on copper, inside a mask opening |

**4. Plot variants.** The same board plotted without aperture macros gives the same image on all 15 layers. Plotted with X2 attributes it gives the same drawing commands, line for line.

**5. Against the data the original boards were built from**, the Gerber, drill, BOM and placement files of the upstream r1.0a production run (`ButterStick_gerbers_2021-01-10_22-45-55.zip`). The Gerber layers were compared as images at 40 pixels per mm.

| Data | Result |
|---|---|
| Outline | Identical |
| Legend, solder mask, paste | No difference larger than 0.05 mm |
| Copper layers 1, 3, 6 and 8 | Identical apart from the removed vias and stubs and the moved via |
| Copper layers 2, 4, 5 and 7 | Every difference is one of those listed in the next section |
| Plated holes | 1202 of the 1215 production holes at the same position and size. The others are the 12 removed vias and the moved via |
| Slots and non-plated holes | Identical |
| Placement | All 312 rows have the position, rotation, side, value and package of the production files |
| BOM | The 306 parts have the value, footprint, manufacturer and part number of the production BOM |

## Against a published capability table

The limits are those JLCPCB publishes for multilayer boards ([capabilities page](https://jlcpcb.com/capabilities/pcb-capabilities), read on 2026-12-22). They are typical of the fabricators that offer filled vias on prototype orders. The GX-85 figures are exact, from KiCad's rule checker.

| Feature | Published limit | GX-85 |
|---|---|---|
| Layers, thickness | up to 32 layers, 1.6 mm standard | 8 layers, 1.6 mm |
| Track and gap, 1 oz | 0.09 mm (3.5 mil) | 0.089 mm |
| Via hole and pad | hole 0.15 mm or more, pad 0.1 mm larger than the hole | 0.20 mm hole in a 0.40 or 0.45 mm pad |
| Filled and capped vias | holes of 0.15 to 0.55 mm | 0.20 mm |
| Via hole to hole | 0.2 mm | 0.30 mm or more |
| Hole wall to copper of another net | 0.2 mm | 0.20 mm or more, except **0.19 mm at 51 places** where a track passes a via |
| Non-plated hole to copper | 0.2 mm | 0.20 mm or more |
| Smallest non-plated hole | 0.5 mm | 0.65 mm |
| Plated slot | 0.35 mm wide or more, length at least twice the width | 0.6 x 1.2 mm and 0.6 x 1.7 mm |
| Copper to routed edge | 0.2 mm | 0.20 mm or more |
| Pad to track | 0.1 mm, 0.09 mm at BGA pads | 0.10 mm or more, except **0.089 to 0.098 mm at 18 places** away from the BGAs |
| SMD pad to pad | 0.15 mm | 0.15 mm or more, except **0.10 mm inside the eight SOT-563 footprints** |
| Legend | lines 0.15 mm, text 1.0 mm high | **lines from 0.12 mm, 15 labels 0.8 mm high** |
| Impedance | +/- 10 % | 100 ohm differential +/- 10 % |

The four items in bold are slightly tighter than the published figure: by 0.01 mm for the hole and pad clearances, by the footprint's own pad gap for the regulators. They are part of the upstream layout, and the original boards were built with them. The fabrication notes list them as intended, so that they do not come back as questions.

## Differences from the upstream production data

1. **Twelve vias and seven track stubs that connected nothing were removed.**
2. **One via was moved by 0.1 mm**, away from a non-plated hole.
3. **Plane copper stays 0.2 mm from the board edge.** In the production data it came within 0.08 to 0.14 mm.
4. **Copper stays 0.20 mm from the non-plated holes, plane copper 0.25 mm.** In the production data it came within 0.10 to 0.15 mm.
5. **The 1.35 V plane on layer 4 has a clearance of 0.10 mm instead of 0.09 mm**, so that all plane copper is 0.20 mm or more from the via holes.
6. **A copper neck 0.013 mm wide on layer 5 was removed.** The production data has the same neck.
7. **The planes were refilled by KiCad 10.** Nine small spots on layers 4 and 5 differ in shape, 0.25 mm2 in total. No connection was added or removed.
8. **The filled logos are plotted without an outline stroke.** In the production data each fill also had a 0.01 mm outline.

The files differ in form as well: this data uses the board corner as origin and G85 slots. The production files used the sheet coordinates and routed slots, mirrored the X of bottom-side parts in the placement file, and listed the logos, the unfitted resistors and the two headers there.

[CHANGES.md](../CHANGES.md) describes each change to the design files.
