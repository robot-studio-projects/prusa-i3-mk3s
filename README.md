# Original Prusa i3 MK3S+ in Robot Studio

The Original Prusa i3 MK3S+ 3D printer rebuilt in [Robot Studio](https://github.com/Niomatic/robot-studio) by an AI agent
working through its MCP server, from Prusa Research's open-source files: the printed parts as Prusa publishes them
(STEP and STL), the frame plates from their DXF drawings, and the travel and drives from Prusa Firmware. Every axis
moves over its full travel, the electronics are wired, and every part has what a workshop needs to make or buy it.

This is a community model of Prusa's open design. It is not made, checked or endorsed by Prusa Research. To build
the real printer, follow [Prusa's own assembly manual](https://help.prusa3d.com/category/original-prusa-i3-mk3s-kit-assembly_1128).

![The printer](images/machine.jpg)

## What it is

| | |
| --- | --- |
| Source | [prusa3d/Original-Prusa-i3](https://github.com/prusa3d/Original-Prusa-i3), branch `MK3S` (printed parts, `Frame/*.dxf`, `Frame/Extrusions.pdf`); [Prusa Firmware](https://github.com/prusa3d/Prusa-Firmware) 3.14.1, `MK3S.h` |
| Build volume | 250 × 210 × 210 mm; travel X 255, Y 216.5 (−4 … 212.5), Z 210 mm, as the firmware sets it |
| X, Y | GT2 belts on 16-tooth pulleys (32 mm per turn, 100 steps/mm), Ø8 smooth rods 370 and 330 mm, LM8UU bearings |
| Z | Two steppers with integrated Tr8×8 lead screws (400 steps/mm), Ø8 × 320 rods |
| Frame | Two 3030 × 205 and two 3030 × 120 extrusions, front and rear plates, the main frame |
| Extruder | Prusa's MK3S+ extruder body, motor plate, cover, idler, filament-sensor cover and fan shroud (ASA); E3D V6 hotend, SuperPINDA, 40 mm hotend fan |
| Electronics | Einsy RAMBo 1.1a (four TMC2130 drivers), 24 V 240 W supply, MK52 magnetic heatbed, 20 × 4 LCD with encoder |
| Model | 96 parts in 9 sub-assemblies, 95 mates, 32 nets; about 6.5 kg |

<img src="images/moving.jpg" alt="The axes moved: X −70, Y +80, Z 130" width="49%"> <img src="images/extruder.jpg" alt="The extruder" width="49%">
<img src="images/lcd.jpg" alt="The LCD on its supports" width="49%"> <img src="images/electronics.jpg" alt="The Einsy RAMBo in its box behind the frame" width="49%">

## What is in this repository

| Folder | What it holds |
| --- | --- |
| [`project/`](project) | The Robot Studio project. Open `project/project.rsproj` in Robot Studio (Open project) to see it in 3D, move the axes and read every part. |
| [`build/1-buy/`](build/1-buy) | The shopping list |
| [`build/2-make/`](build/2-make) | Every made part by workshop: the printed parts as STL, 3MF and STEP with Prusa's print settings (PETG, 0.2 mm layers, 20 % grid infill, no supports), and the metal parts with drawings |
| [`build/4-assemble/`](build/4-assemble) | The order of the sub-assemblies, each with its parts and designators |
| [`build/README.txt`](build/README.txt) | What it takes to build it, step by step, as Robot Studio writes it |
| [`images/`](images) | The renders on this page |

Robot Studio checks the design after every change. This version has no errors: X, Y and Z are free over their whole
travel, and the printer stands on its feet in physics. The warnings left are Prusa's own press fits (the LM8UU
bearings in the x-ends' Ø14.8 bores) and the simplified hotend touching the extruder by 0.6 mm³.

## How it was worked out

- The printed parts come straight from Prusa's STEP files, or from the STL files where Prusa publishes no STEP (the
  x-ends, x-carriage, z-axis holders, Einsy box). Files holding a left and a right part were split into their bodies.
- The frame plates are cut from Prusa's DXF drawings (the front plate's drawing is upside down). The Y rod holders sit
  on the extrusions with their tab in the slot, which puts the Y rods 3 mm below the plates' top edge.
- The Z rods are 364 mm apart: the 370 mm X rods sit 35.5 mm deep in x-end-motor and 27.5 mm in x-end-idler, measured
  in Prusa's STL. That gives exactly the firmware's 255 mm of X travel.
- The x-ends are mounted with their printed top facing down, X rods 15 mm behind the Z rods: the only way the bed's
  216.5 mm of Y travel fits between the rod holders.
- The extruder parts were placed by matching their screw holes to the extruder body's, then measuring every candidate
  pose for interference. The fan shroud follows Prusa's kit guide: it hangs on the hotend fan's lower front M3x20 screw,
  centred under the nozzle, its tab in the cover's slot. The SuperPINDA ends up 23 mm right of the nozzle and 5 mm behind it, as the firmware's probe
  offsets say.

## Status and limits

This is a model, not a tested build. Prusa publishes no drawing of the main frame and some dimensions; these are
derived or assumed:

- **Main frame:** 6 mm thick (the spool holder's 6.5 mm clip slot), every hole from the part bolted to it, outline
  estimated. Plate thicknesses (front and rear 6 mm, Y carriage 3 mm) and alloys are assumed.
- Heatbed spacers 5 mm, print sheet 0.8 mm, E3D V6 62.2 mm overall, rubber feet 20 mm; motor torques are typical
  NEMA 17 values; the PSU's outline and the LCD board's are estimated.
- **Not placed yet:** the print fan (5015) and its support — the kit guide says how they go on, but the fan's hole
  spacing and outlet are not in Prusa's files and no pose satisfied the guide without colliding; the filament-sensor
  lever; the extruder and heatbed cable clips, the Einsy hinges, the PSU cover and the spool holders — no hole or face
  in Prusa's files fixes where they sit. They are left out rather than guessed. Screws and cables are not drawn; belts are drawn as their
  free runs.
- The printer runs Prusa Firmware 3.14.1 (MK3S variant) — flash Prusa's release. Robot Studio did not regenerate it.

## Licence

Prusa Research publishes the Original Prusa i3 under the GNU General Public License: the repository carries the
[GPL v2 text](LICENSE), and its SCAD sources and parts list say GNU GPL v3. This model and its files are derived from
those files and are distributed under the same GNU GPL. "Original Prusa" is Prusa Research's name; it is used here only
to say which printer this models.
