# Changes from the upstream design

**Source.** <https://github.com/butterstick-fpga/butterstick-hardware>, directory `hardware/ButterStick_r1.0`, commit `0694ddfa9824a07f0c6c6981186e45f80187659c` (2023-09-19). Original design by Greg Davill (GsD), CERN Open Hardware Licence v1.2.

**Modified on 2026-12-22.** The modifications are:

1. **Project renamed.** `ButterStick.kicad_pro`, `ButterStick.kicad_sch` and `ButterStick.kicad_pcb` became `gx85.kicad_pro`, `gx85.kicad_sch` and `gx85.kicad_pcb`. The sub-sheet file names are unchanged.
2. **File format.** The 16 schematic files and the board were converted from the KiCad 6 format to the KiCad 10 format (schematic version 20260306, board version 20260206). KiCad 6 kept the reference designators, unit assignments and page numbers of the whole hierarchy in the root schematic. They were carried over into the sheet files: 588 symbol instances on 18 sheets. The 8 bus aliases moved from the root schematic to the project file.
3. **Title blocks.** In every sheet and in the board the title is now "GX-85", the company field is removed, and comments 3 and 4 carry the origin and the modification notice. Date, revision and the other comments are as upstream.
4. **Board net names.** 83 automatically named nets, on 175 pads, were renamed to the names KiCad 10 derives from the schematic, for example `Net-(J1-PadA5)` to `Net-(J1-CC1)`. This is what "Update PCB from Schematic" does. No copper, footprint, zone or text was moved or edited.
5. **Project settings.** `gx85.kicad_pro` is a new KiCad 10 project file with ERC and DRC severities, board minimums and the default net class. `gx85.kicad_dru` is a new custom rule file.
6. **Not carried over.** The empty, unused sheet file `TestPonts.kicad_sch`. The project library tables, which point at git submodules of the upstream repository. Everything outside `hardware/ButterStick_r1.0`: older revisions, documentation and mechanical files.

Not modified: the circuit, component values, footprints, placement, routing, zones, stack-up and silkscreen artwork.

## How the conversion was checked

All checks were run with KiCad 10.0.6.

- The netlist exported from this project is identical to the netlist exported from the unmodified upstream files: 342 components, 349 nets and 1532 pin connections, with the same references, values, footprints, sheet paths, net names and net members.
- ERC reports the same 321 findings, by type and count, for this project and for the unmodified upstream files.
- The board has 0 unconnected items. After the net renaming the schematic parity check reports no net conflicts.
- Apart from the 83 net names and the title block, the board holds the same items (19,487 track segments, 1,163 vias, 53 zones, and all footprints and graphics) as the upstream board converted by KiCad.
- When KiCad loads and saves each schematic file and the board again, the files come out byte for byte the same.

## Note for anyone repeating the conversion

`kicad-cli sch upgrade` in KiCad 10.0.6 rewrote only the file named on the command line and did not carry over the KiCad 6 instance data or the bus aliases. A plain command-line upgrade of the upstream files therefore loses the reference designators of the sub-sheets. If you convert the upstream files yourself, compare the netlists before and after.
