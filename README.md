# Robot Studio i3 MK3S+

A 3D printer designed in [Robot Studio](https://github.com/Niomatic/robot-studio) by an AI agent working through its
MCP server, built on the open-source **Original Prusa i3 MK3S+** by Prusa Research. It uses Prusa's printed parts as
Prusa publishes them (STEP and STL), the frame plates from Prusa's DXF drawings, and the travel and drives from Prusa
Firmware. Every axis moves over its full travel, the electronics are wired, and every part has what a workshop needs to
make it or buy it. The printed covers carry the Robot Studio mark, and every drawing carries a Robot Studio part number.

This design is based on Prusa Research's work. It is not made, checked or endorsed by Prusa Research. To build the
printer, follow [Prusa's own assembly manual](https://help.prusa3d.com/category/original-prusa-i3-mk3s-kit-assembly_1128).
The parts and the steps are the same.

![The printer](images/machine.jpg)

## What it is

| | |
| --- | --- |
| Based on | [prusa3d/Original-Prusa-i3](https://github.com/prusa3d/Original-Prusa-i3), branch `MK3S` (printed parts, `Frame/*.dxf`, `Frame/Extrusions.pdf`, the SCAD sources); [Prusa Firmware](https://github.com/prusa3d/Prusa-Firmware) 3.14.1, `MK3S.h`; Prusa's MK3S+ kit assembly guide |
| Build volume | 250 × 210 × 210 mm; travel X 255, Y 216.5 (−4 … 212.5), Z 210 mm, as the firmware sets it |
| X, Y | GT2 belts on 16-tooth pulleys (32 mm per turn, 100 steps/mm), Ø8 smooth rods 370 and 330 mm, LM8UU bearings |
| Z | Two steppers with integrated Tr8×8 lead screws (400 steps/mm), Ø8 × 320 rods |
| Frame | Two 3030 × 205 and two 3030 × 120 extrusions, front and rear plates, the main frame |
| Extruder | Prusa's MK3S+ extruder body, motor plate, cover, idler, filament-sensor cover and lever, fan shroud (ASA) and print-fan support; E3D V6 hotend, SuperPINDA, 40 mm hotend fan, 5015 print fan |
| Electronics | Einsy RAMBo 1.1a (four TMC2130 drivers) in its hinged box, 24 V 240 W supply, MK52 magnetic heatbed, 20 × 4 LCD with encoder |
| Model | 105 parts in 9 sub-assemblies, 104 mates, 35 nets; about 6.6 kg |

<img src="images/moving.jpg" alt="The axes moved: X −70, Y +80, Z 130" width="49%"> <img src="images/extruder.jpg" alt="The extruder with the print fan in the fan shroud and its support" width="49%">
<img src="images/lcd.jpg" alt="The LCD cover with the Robot Studio mark" width="49%"> <img src="images/electronics.jpg" alt="The Einsy box on its hinges and the PSU with its cover behind the frame" width="49%">

## Robot Studio marking

| Where | What |
| --- | --- |
| LCD cover (RS-I3-039) | Prusa's engraved "ORIGINAL PRUSA" is filled, and the Robot Studio badge and name are engraved 0.6 mm deep in its place |
| PSU cover (RS-I3-035) | Prusa's logo is filled, and the Robot Studio badge and name are engraved in the top face |
| Drawings | Every made part is numbered RS-I3-001 … RS-I3-043 and marked "Drawn: Robot Studio"; Prusa's codes stay in the part descriptions |
| Schematic | The title block reads Robot Studio, revision 1.2 |
| Circuit boards | None are designed here: the Einsy RAMBo, the LCD board and the MK52 are bought as Prusa sells them, so no copper carries a mark |

## What is in this repository

| Folder | What it holds |
| --- | --- |
| [`project/`](project) | The Robot Studio project. Open `project/project.rsproj` in Robot Studio (Open project) to see it in 3D, move the axes and read every part. |
| [`build/1-buy/`](build/1-buy) | The shopping list |
| [`build/2-make/`](build/2-make) | Every made part by workshop: the printed parts as STL, 3MF and STEP with Prusa's print settings (PETG, 0.2 mm layers, 20 % grid infill, no supports), and the metal parts with drawings |
| [`build/4-assemble/`](build/4-assemble) | The order of the sub-assemblies, each with its parts and designators |
| [`build/README.txt`](build/README.txt) | What it takes to build it, step by step, as Robot Studio writes it |
| [`images/`](images) | The renders on this page |

Robot Studio checks the design after every change. This version has no errors. X, Y and Z are free over their whole
travel, and the printer stands on its feet in physics. The warnings left are small overlaps that Prusa's own parts have
or that come from simplified bought parts:

- the LM8UU bearings in the x-ends' Ø14.8 bores, a press fit;
- the Z motors' lead screws touching the z-screw covers by 3.4 mm³;
- the simplified hotend touching the extruder by 0.6 mm³;
- the fan shroud touching the extruder cover by 0.9 mm³.

Robot Studio's travel check samples each axis at eight points, so the axes were also stepped every 10 to 15 mm, and
through each point where a U-bolt passes the frame. That found one real fault, now fixed: the U-bolts under the Y
carriage were drawn with a straight bottom bar, which hit the frame's window edge as the bed passed. They are drawn
as bent wire now, and their round bottom passes through the frame's notches.

## How it was worked out

- The printed parts come straight from Prusa's STEP files, or from the STL files where Prusa publishes no STEP (the
  x-ends, x-carriage, z-axis holders, Einsy box). Files holding a left and a right part were split into their bodies.
- The frame plates are cut from Prusa's DXF drawings (the front plate's drawing is upside down). The Y rod holders sit
  on the extrusions with their tab in the slot, which puts the Y rods 3 mm below the plates' top edge.
- The Z rods are 364 mm apart. The 370 mm X rods sit 35.5 mm deep in x-end-motor and 27.5 mm in x-end-idler, measured
  in Prusa's STL. That gives exactly the firmware's 255 mm of X travel.
- The x-ends are mounted with their printed top facing down, and the X rods are 15 mm behind the Z rods. That is the
  only way the bed's 216.5 mm of Y travel fits between the rod holders.
- The extruder parts were placed by matching their screw holes to the extruder body's, then measuring every candidate
  pose for interference. The fan shroud follows Prusa's kit guide: it hangs on the hotend fan's lower front M3x20 screw,
  centred under the nozzle, its tab in the cover's slot. The SuperPINDA ends up 23 mm right of the nozzle and 5 mm
  behind it, as the firmware's probe offsets say.
- **Einsy box.** It is placed as `Einsy-base.scad` draws it. Its "upper" end is at the top, where the USB port, the
  reset button and the extruder cable clip are. The heatbed cable enters the rear panel lower down, its floor faces
  outward and its door faces inward.
  - The door hangs on the two Einsy hinges screwed to the frame, as the kit guide mounts it.
  - The two cable clips sit where the SCAD draws them. Their STL files are the box's frame shifted by (−70, −110, 0)
    and (6, −28, −28).
  - The box stands 0.5 mm off the frame. That lets the door's closing cones, closing screw and clip notch meet the
    box, and lets its hinge axis sit on the hinges' pins at the same time.
- **Spool holder.** It clips onto the middle of the frame's top bar, as the kit guide says: its three crush ribs rest on
  the top edge, its jaw hooks over the front face, and its tooth catches the bar's lower edge. That makes the top bar
  39.6 mm high. The spool tube runs along X, 127 mm above the frame and behind it, clear of the X carriage at full Z.
- **PSU cover.** It slides onto the PSU's terminal end with its screw bosses on the PSU, as Electronics step 28 shows.
- **Print fan and its support.** The support is screwed to the cover's front, at the cover's nut 7 mm left of centre.
  That is the only place where its inclined hole (48° in `print-fan-support.scad`) runs parallel to the cover's diagonal
  hole. The two holes are then 57.14 mm apart, and a 5015 blower's holes are 57.3 ± 0.3 apart. The fan hangs on two
  M3x20 screws through them, its outlet in the fan shroud's socket and its back on the shroud's back plate, as E-axis
  steps 41 to 45 show. It runs from the Einsy's FAN1 connector.
- **Filament-sensor lever.** It pivots on its M3x18 screw in the extruder body, on the floor of its pocket. Only one
  pose clears the body: turned so that its magnet sits level with the body's magnet slot, as E-axis step 6 needs
  (the two magnets repel). It swings 11.5°, from −10.5° to +1°, and is drawn where the magnets push it.

## Status and limits

This is a model, not a tested build. Prusa publishes no drawing of the main frame and leaves some dimensions out. These
are derived or assumed:

- **Main frame:** 6 mm thick, from the spool holder's 6.5 mm clip slot. Every hole comes from the part bolted to it, and
  the top bar's height comes from the spool holder's grip. The outline is estimated. Plate thicknesses (front and rear
  6 mm, Y carriage 3 mm) and alloys are assumed.
- **Assumed sizes:**
  - heatbed spacers 5 mm, print sheet 0.8 mm, E3D V6 62.2 mm overall, rubber feet 20 mm;
  - motor torques are typical NEMA 17 values;
  - the PSU is 40 × 96.6 × 175 mm (its width from the inside of Prusa's PSU cover);
  - the LCD board's outline is estimated;
  - the print fan's outline, holes and outlet come from two makers' 5015 drawings (SOFASCO DB5015, Mechatronics
    B5015), and its outlet's length from the fan shroud's socket. Prusa publishes no drawing of its fan.
- **Not drawn:** the filament sensor's IR board, the Adapter-printer with its steel ball, and the two magnets.
- Screws and cables are not drawn, and belts are drawn as their free runs.
- The printer runs Prusa Firmware 3.14.1 (MK3S variant). Flash Prusa's release; Robot Studio did not regenerate it.

## Licence

Prusa Research publishes the Original Prusa i3 under the GNU General Public License. Its repository carries the
[GPL v2 text](LICENSE), and its SCAD sources and parts list say GNU GPL v3. This design and its files are derived from
Prusa's files and are distributed under the same GNU GPL. "Original Prusa" is Prusa Research's name. It is used here only
to credit the design this printer is built on. The marks on this printer's parts are Robot Studio's.
