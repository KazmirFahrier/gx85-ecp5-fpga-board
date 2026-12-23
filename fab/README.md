# GX-85 fabrication and assembly data

GX-85 Rev B, data issue 7, 2026-12-23, generated with KiCad 10.0.6 from `gx85.kicad_pcb` and `gx85.kicad_sch` in this repository. Issue 7 corrects statements in the notes, the drawings and this file. The Gerber, drill, netlist, job, BOM and placement files are those of issue 6.

Rev B is Rev A without the open-hardware gear and the three SYZYGY logos, and with the new revision and date in both legends. The two are electrically identical.

## Ordering

**Bare boards.** Upload [`gx85-fabrication.zip`](gx85-fabrication.zip) as it is. It holds the Gerber and drill files, the netlist, and the fabrication notes as text and as a drawing. The notes state every requirement and answer the usual engineering questions in advance.

On the order form, choose:

| Option | Value |
|---|---|
| Layers | 8 |
| Size | 80 mm x 49 mm (the job file says 80.1 x 49.1 mm because it adds the 0.1 mm width of the outline line) |
| Thickness | 1.6 mm |
| Stack-up | Custom, as in section 3 of the notes: 0.075 mm prepreg between layers 1-2 and 7-8, 0.130 mm core between 2-3 and 6-7. Do not choose a standard stack-up |
| Material | FR-4, Tg 170 |
| Copper | 1 oz outer, 1 oz inner. Choose the inner copper: 0.5 oz is a common default |
| Smallest track and gap | 0.089 mm (3.5 mil) |
| Smallest hole | 0.2 mm, in a 0.4 mm pad |
| Via option | 0.20 mm hole with a 0.40 mm pad. 535 holes have this size (531 vias and the four holes of U18). Fabricators list it as an option of its own, often with a surcharge for 0.2 mm holes with pads under 0.45 mm |
| Via process | Epoxy filled and capped (via in pad) |
| Surface finish | ENIG |
| Solder mask, legend | Blue, white |
| Impedance control | Yes. The table is in the notes |
| Electrical test | 100 % |

Put this in the remark field, or send it to the fabricator:

> Please read gx85-fab-notes.txt. Section 3: custom stack-up, 100 ohm differential. Section 5: features tighter than your standard limits are intended; please confirm you can build them. The four 0.20 mm holes of U18 (tool T2) are vias: fill, cap and plate over like the others. Make the solder mask openings the size of the pads, or remove the 32 narrow mask webs in the SOT-563 footprints.

**Assembly.** Send [`gx85-assembly.zip`](gx85-assembly.zip) as well. It holds the BOM, the placement files, the paste layers, the assembly drawing and the assembly notes.

The fabricator must offer 8 layers, 0.089 mm tracks and gaps, 0.20 mm vias that are filled and capped, and controlled impedance. That is an advanced service at most prototype fabricators, not the cheapest one.

## Contents

The two folders hold the files of the two archives, unpacked. The assembly archive also holds the two paste layers and the board outline. These three files are unpacked only in `fabrication/`.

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
| `fabrication/gx85-fab-drawing.pdf` | The notes and the drill maps, with a hole table, as a drawing |
| `assembly/gx85-bom.csv` | Bill of materials: 57 lines, 306 parts, each with a manufacturer part number |
| `assembly/gx85-top-pos.csv`, `gx85-bottom-pos.csv` | Component placement |
| `assembly/gx85-assembly-notes.txt` | Assembly notes, with a list of the pin 1 and polarity marks |
| `assembly/gx85-assembly-drawing.pdf` | Reference designators and pin 1 marks, top and bottom, and the notes |

The Gerber files are RS-274X in mm. Their attributes are written as comments, so the files hold no X2 commands and load in any CAM system. Slots are G85 commands in the drill file. Gerber, drill and placement files share one origin, the top left corner of the board.

## How the data was checked

**1. Design rules.** KiCad 10.0.6 with the zones refilled: 0 errors, 0 unconnected items, no difference between board and schematic. A second refill leaves the board file unchanged. The 75 warnings, and the checks that are switched off, are listed in the [main README](../README.md).

**2. The Gerber files carry the netlist.** The nets were rebuilt from the eight copper Gerber files and the plated drill file alone, with a Gerber reader that is independent of KiCad, and compared with the IPC-D-356 netlist: 2764 test points on 349 nets.

- No net is split. Every plated hole has copper on all eight layers.
- No two nets are joined, apart from the four joints the schematic intends: the solder jumpers JP1 to JP3, closed in copper, and the net tie NT1.
- Copper that belongs to no net: only pads. These are the fiducials FID1 to FID6, the mounting holes H1 and H2, the standoff holes of J3 to J5, and the unconnected balls G8, J1, J9, L1 and L9 of U11 and U12. The netlist lists them as N/C.

**3. Checks a fabricator runs on incoming data**, made on the Gerber and drill files at 0.01 mm per pixel. The design value follows in brackets where the method resolves less than the design.

| Check | Result |
|---|---|
| Gap between different nets | None under 0.065 mm (design minimum 0.089 mm; the method resolves 0.02 mm) |
| Copper width | Nothing narrower than 0.07 mm. No stroke thinner than 0.089 mm in the copper files. The narrowest neck in a plane is 0.087 mm (+3V3, layer 4; from KiCad) |
| Annular ring | 0.09 mm or more on every plated hole, on all eight layers (design 0.10 mm) |
| Hole wall to copper of another net | 0.18 mm or more (design 0.19 mm) |
| Non-plated hole to copper | 0.19 mm or more (design 0.20 mm) |
| Hole to hole, wall to wall | 0.30 mm or more |
| Copper to board edge | None closer than 0.19 mm (design 0.20 mm) |
| Solder mask | No opening exposes two nets. The only webs under 0.125 mm are the 32 between the pads of the eight SOT-563 regulators |
| Legend | No legend on a mask opening or outside the board. No line thinner than 0.12 mm |
| Paste | Every aperture lies on copper, inside a mask opening |

**4. Plot variants.** The same board plotted without aperture macros gives the same image on all 15 layers. Plotted with X2 attributes it gives the same drawing commands, line for line.

**5. Against the data the original boards were built from**, the Gerber, drill, BOM and placement files of the upstream r1.0a production run (`ButterStick_gerbers_2021-01-10_22-45-55.zip`). The Gerber layers were compared as images at 40 pixels per mm. The comparison was made with data issue 2. The later issues differ from issue 2 only by the marks (points 8 to 10 below).

| Data | Result |
|---|---|
| Outline | Identical |
| Legend, solder mask, paste | No difference larger than 0.05 mm, apart from the marks |
| Copper layers 1, 3, 6 and 8 | Identical apart from the removed vias and stubs, the moved via and, on layer 1, the marks |
| Copper layers 2, 4, 5 and 7 | Every difference is one of those listed in the next section |
| Plated holes | 1202 of the 1215 production holes at the same position and size. The others are the 12 removed vias and the moved via |
| Slots and non-plated holes | Identical |
| Placement | All 312 rows have the position, rotation, side, value and package of the production files |
| BOM | The 306 parts have the value, footprint, manufacturer and part number of the production BOM |

## Against a published capability table

The limits are those JLCPCB publishes for multilayer boards ([capabilities page](https://jlcpcb.com/capabilities/pcb-capabilities), all figures read from that page on 2026-12-22). They are typical of the fabricators that offer filled vias on prototype orders. The GX-85 figures are exact, from KiCad's rule checker and the design data. Only the distance from legend to pad is measured on images of the Gerber files, at 0.01 mm per pixel. Figures in bold are tighter than the published limit. The table names every published limit for multilayer boards with 1 oz copper that applies to a feature of this board. It leaves out the rows for features the board does not have (castellated holes, plated edges, blind slots, back-drilling, non-plated slots, copper rings on non-plated holes, hatched copper, coils, vias plugged with solder mask, V-cuts and panels), and tolerances and recommendations.

| Feature | Published limit | GX-85 |
|---|---|---|
| Layers, thickness | up to 32 layers, 1.6 mm standard | 8 layers, 1.6 mm |
| Track and gap, 1 oz | 3.5 mil, given as 0.09 mm | 3.5 mil, which is 0.0889 mm exactly. The page accepts 3 mil in BGA fan-outs |
| Tracks of the same net, side by side | 0.25 mm | **from 0.089 mm** on 49 signal nets, most of them in the length-matching meanders of the memory nets |
| Via hole and pad | hole 0.15 mm or more, pad 0.1 mm larger than the hole | 0.20 mm hole in a 0.40 or 0.45 mm pad |
| Filled and capped vias | holes of 0.15 to 0.55 mm | 0.20 mm |
| Via hole to hole | 0.2 mm | 0.30 mm or more |
| Pad hole to pad hole | 0.45 mm | 0.45 mm or more between pad holes. The page has no row for a pad hole next to a via, or for a non-plated hole. Applied to these too, which is our stricter reading, the figure is missed at two places: **0.300 mm at one place**, pad 8 of U18 to a via of the same net (+5V), and **0.346 mm at one place**, a peg hole of J5 to a +2V5 via |
| Ring of component holes | 0.15 mm (0.20 mm recommended) | 0.20 mm or more, except **0.10 mm at the four holes of U18** |
| Component hole to track, outer layers | 0.28 mm | 0.28 mm or more |
| Component hole to inner copper | 0.30 mm | 0.30 mm or more, except the four holes of U18: **0.20 mm on layers 2, 4 and 7** and **0.25 mm on layer 5** |
| Hole wall to copper of another net | 0.2 mm | 0.20 mm or more, except **0.19 mm at 51 places** where a track passes a via |
| Non-plated hole to copper | 0.2 mm | 0.20 mm or more |
| Smallest non-plated hole | 0.5 mm | 0.65 mm |
| Plated slot | 0.35 mm wide or more, length at least twice the width | 0.6 x 1.2 mm and 0.6 x 1.7 mm |
| Copper to routed edge | 0.2 mm | 0.20 mm or more |
| Pad to track | 0.1 mm, 0.09 mm at BGA pads | 0.10 mm or more, except **0.090 to 0.098 mm at 16 places** outside the BGAs: U3 (12), U9 (2), U6 and U10. At the balls of U4 it is 0.090 mm or more |
| SMD pad to pad | 0.15 mm | 0.15 mm or more, except **0.10 mm inside the eight SOT-563 footprints** |
| BGA pad | 0.2 mm | 0.40 mm |
| Smallest SMD pad | 0.25 x 0.25 mm | 0.25 mm or wider, except **0.20 mm at 15 pads**: all seven of U3 and eight of U18 |
| Solder mask web | 0.10 mm | 0.10 mm or more, except **0.03 mm at 32 places** inside the eight SOT-563 footprints, as drawn. The page gives this limit as pad spacing. The pads are 0.10 mm apart, so with openings the size of the pads the row is just met |
| Solder mask opening to track | 0.09 mm | **from 0.055 mm**, as drawn. 60 pairs of a pad and a neighbouring net are under the limit. The openings are drawn 0.035 mm larger than the pads. The fabricator is allowed to make them the size of the pads, and then the row is met: the smallest gap from a pad to a track is 0.0900 mm |
| Legend to pad | 0.15 mm | **from 0.07 mm** beside many small parts and test points; clear of every mask opening |
| Legend | lines 0.15 mm, text 1.0 mm high | **lines from 0.12 mm, 15 labels 0.8 mm high** |
| Impedance | +/- 10 % | 100 ohm differential +/- 10 % |

Twelve rows have a figure in bold: the board misses **twelve published figures as drawn, and ten if the fabricator makes the solder mask openings the size of the pads**. One of them, pad hole to pad hole, is counted in our stricter reading; as published it is met. The rows for the mask web and for mask opening to track are met then. All twelve come from the upstream layout, and the original boards were built with them. The fabrication notes list them as intended, so that they do not come back as questions.

- **Three rows concern the small holes of U18** (ring, inner copper, hole to hole). These four holes are 0.20 mm wide, lie inside the solder pads 1, 2, 7 and 8 and take no lead. They are vias in function, but KiCad writes them to the drill file as component holes, so a check of the data applies the limits for component holes. The notes tell the fabricator to make them as vias. By the limits for vias (hole to hole 0.2 mm, hole to copper 0.2 mm, pad 0.1 mm larger than the hole) they pass.
- **The peg hole of J5** is not plated and is 0.346 mm from the via that this project moved away from it. In the upstream layout the distance was 0.290 mm.
- **The 32 mask webs** are too narrow as drawn. The notes ask the fabricator either to make the openings the size of the pads, which gives webs of 0.10 mm, or to remove the webs, so that each row of SOT-563 pads shares one opening.
- **Tracks of the same net** that lie close together cannot make a short between nets. The figure concerns the shape of the meanders, and every such gap is as wide as the smallest gap between nets or wider.
- The hole wall and the pad to track gap miss their limits by about 0.01 mm.

## Differences from the upstream production data

1. **Twelve vias and seven track stubs that connected nothing were removed.**
2. **One via was moved by 0.1 mm**, away from a non-plated hole.
3. **Plane copper stays 0.2 mm from the board edge.** In the production data it came within 0.08 to 0.14 mm.
4. **Copper stays 0.20 mm from the non-plated holes, plane copper 0.25 mm.** In the production data it came within 0.10 to 0.15 mm.
5. **The 1.35 V plane on layer 4 has a clearance of 0.10 mm instead of 0.09 mm**, so that all plane copper is 0.20 mm or more from the via holes.
6. **A copper neck 0.013 mm wide on layer 5 was removed.** The production data has the same neck.
7. **The planes were refilled by KiCad 10.** Nine small spots on layers 4 and 5 differ in shape, 0.25 mm2 in total. No connection was added or removed.
8. **The upstream marks were removed**: the name logo, the revision and the butter drawing from both legends, the "GsD" logo from layer 1 and the top solder mask, and the date from layer 1. Nothing took their place: layer 1 has no plane there.
9. **The open-hardware gear was removed** from layer 1 and the top solder mask, **and the three SYZYGY logos** from the top legend. Layer 1 has no plane there.
10. **The marks of this board were added** to both legends: name, revision, date and origin.

The files differ in form as well: this data uses the board corner as origin and G85 slots. The production files used the sheet coordinates and routed slots, mirrored the X of bottom-side parts in the placement file, and listed the logos, the unfitted resistors and the two headers there.

[CHANGES.md](../CHANGES.md) describes each change to the design files.
