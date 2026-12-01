Robot Studio i3 MK3S+ — what it takes to build it
Written by Robot Studio on 2026-12-01. Do the steps in order.

1. Buy the standard parts — 1-buy/
   shopping-list.pdf is laid out to print; shopping-list.csv has every designator and every wire's cut lengths.

2. Make the custom parts and the circuit boards — 2-make/
   3D printing · PETG (3d-print/) — A 3D printer (FDM). Every part: 0.2 mm layers · 2 walls · 20 % grid infill · no supports
   - 4 × Y-rod-holder — y-rod-holder_x4.stl, y-rod-holder_x4.3mf, y-rod-holder_x4.step, y-rod-holder_x4-drawing.pdf
     3D print — as modelled, its −Z face on the bed — Prusa: 0.2 mm layer height, infill 20 % grid, no supports, PETG.
     Prusa's file y-rod-holder.stp (STEP). Prusa prints the extruder parts in black.
   - 2 × Z-screw-cover — z-screw-cover_x2.stl, z-screw-cover_x2.3mf, z-screw-cover_x2.step, z-screw-cover_x2-drawing.pdf
     3D print — as modelled, its −Z face on the bed — Prusa: 0.2 mm layer height, infill 20 % grid, no supports, PETG.
     Prusa's file z-screw-cover.stl (STL, already in print orientation). Prusa prints the extruder parts in black.
   - 1 × Cable-holder — cable-holder_x1.stl, cable-holder_x1.3mf, cable-holder_x1.step, cable-holder_x1-drawing.pdf
     3D print — as modelled, its −Z face on the bed — Prusa: 0.2 mm layer height, infill 20 % grid, no supports, PETG.
     Prusa's file cable-holder.stl (STL, already in print orientation). Prusa prints the extruder parts in black.
   - 1 × Einsy-base — einsy-base_x1.stl, einsy-base_x1.3mf, einsy-base_x1.step, einsy-base_x1-drawing.pdf
     3D print — as modelled, its −Z face on the bed — Prusa: 0.2 mm layer height, infill 20 % grid, no supports, PETG.
     Prusa's file Einsy-base.stl (STL, already in print orientation). Prusa prints the extruder parts in black.
   - 1 × Einsy-doors — einsy-doors_x1.stl, einsy-doors_x1.3mf, einsy-doors_x1.step, einsy-doors_x1-drawing.pdf
     3D print — as modelled, its −Z face on the bed — Prusa: 0.2 mm layer height, infill 20 % grid, no supports, PETG.
     Prusa's file Einsy-doors.stl (STL, already in print orientation). Prusa prints the extruder parts in black.
   - 1 × Einsy-hinge (lower) — einsy-hinge-lower_x1.stl, einsy-hinge-lower_x1.3mf, einsy-hinge-lower_x1.step, einsy-hinge-lower_x1-drawing.pdf
     3D print — as modelled, its −Z face on the bed — Prusa: 0.2 mm layer height, infill 20 % grid, no supports, PETG.
     Prusa's file Einsy-hinges.2.stl (STL, already in print orientation). Prusa prints the extruder parts in black.
   - 1 × Einsy-hinge (upper) — einsy-hinge-upper_x1.stl, einsy-hinge-upper_x1.3mf, einsy-hinge-upper_x1.step, einsy-hinge-upper_x1-drawing.pdf
     3D print — as modelled, its −Z face on the bed — Prusa: 0.2 mm layer height, infill 20 % grid, no supports, PETG.
     Prusa's file Einsy-hinges.1.stl (STL, already in print orientation). Prusa prints the extruder parts in black.
   - 1 × Extruder-body — extruder-body_x1.stl, extruder-body_x1.3mf, extruder-body_x1.step, extruder-body_x1-drawing.pdf
     3D print — as modelled, its −Z face on the bed — Prusa: 0.2 mm layer height, infill 20 % grid, no supports, PETG.
     Prusa's file extruder-body.stp (STEP). Prusa prints the extruder parts in black.
   - 1 × Extruder-cable-clip — extruder-cable-clip_x1.stl, extruder-cable-clip_x1.3mf, extruder-cable-clip_x1.step, extruder-cable-clip_x1-drawing.pdf
     3D print — as modelled, its −Z face on the bed — Prusa: 0.2 mm layer height, infill 20 % grid, no supports, PETG.
     Prusa's file Extruder-cable-clip.stl (STL, already in print orientation). Prusa prints the extruder parts in black.
   - 1 × Extruder-cover — extruder-cover_x1.stl, extruder-cover_x1.3mf, extruder-cover_x1.step, extruder-cover_x1-drawing.pdf
     3D print — as modelled, its −Z face on the bed — Prusa: 0.2 mm layer height, infill 20 % grid, no supports, PETG.
     Prusa's file extruder-cover.stp (STEP). Prusa prints the extruder parts in black.
   - 1 × Extruder-idler — extruder-idler_x1.stl, extruder-idler_x1.3mf, extruder-idler_x1.step, extruder-idler_x1-drawing.pdf
     3D print — as modelled, its −Z face on the bed — Prusa: 0.2 mm layer height, infill 20 % grid, no supports, PETG.
     Prusa's file extruder-idler.stp (STEP). Prusa prints the extruder parts in black.
   - 1 × Extruder-motor-plate — extruder-motor-plate_x1.stl, extruder-motor-plate_x1.3mf, extruder-motor-plate_x1.step, extruder-motor-plate_x1-drawing.pdf
     3D print — as modelled, its −Z face on the bed — Prusa: 0.2 mm layer height, infill 20 % grid, no supports, PETG.
     Prusa's file extruder-motor-plate.stp (STEP). Prusa prints the extruder parts in black.
   - 1 × FS-cover — fs-cover_x1.stl, fs-cover_x1.3mf, fs-cover_x1.step, fs-cover_x1-drawing.pdf
     3D print — as modelled, its −Z face on the bed — Prusa: 0.2 mm layer height, infill 20 % grid, no supports, PETG.
     Prusa's file fs-cover.stp (STEP). Prusa prints the extruder parts in black.
   - 1 × FS-lever — fs-lever_x1.stl, fs-lever_x1.3mf, fs-lever_x1.step, fs-lever_x1-drawing.pdf
     3D print — as modelled, its −Z face on the bed — Prusa: 0.2 mm layer height, infill 20 % grid, no supports, PETG.
     Prusa's file fs-lever.stp (STEP). Prusa prints the extruder parts in black.
   - 1 × Heatbed-cable-clip — heatbed-cable-clip_x1.stl, heatbed-cable-clip_x1.3mf, heatbed-cable-clip_x1.step, heatbed-cable-clip_x1-drawing.pdf
     3D print — as modelled, its −Z face on the bed — Prusa: 0.2 mm layer height, infill 20 % grid, no supports, PETG.
     Prusa's file Heatbed-cable-clip.stl (STL, already in print orientation). Prusa prints the extruder parts in black.
   - 1 × Heatbed-cable-cover — heatbed-cable-cover_x1.stl, heatbed-cable-cover_x1.3mf, heatbed-cable-cover_x1.step, heatbed-cable-cover_x1-drawing.pdf
     3D print — as modelled, its −Z face on the bed — Prusa: 0.2 mm layer height, infill 20 % grid, no supports, PETG.
     Prusa's file heatbed-cable-cover.stl (STL, already in print orientation). Prusa prints the extruder parts in black.
   - 1 × Heatbed-cable-cover-clip — heatbed-cable-cover-clip_x1.stl, heatbed-cable-cover-clip_x1.3mf, heatbed-cable-cover-clip_x1.step, heatbed-cable-cover-clip_x1-drawing.pdf
     3D print — as modelled, its −Z face on the bed — Prusa: 0.2 mm layer height, infill 20 % grid, no supports, PETG.
     Prusa's file heatbed-cable-cover-clip.stl (STL, already in print orientation). Prusa prints the extruder parts in black.
   - 1 × LCD-cover (Robot Studio) — lcd-cover-robot-studio_x1.stl, lcd-cover-robot-studio_x1.3mf, lcd-cover-robot-studio_x1.step, lcd-cover-robot-studio_x1-drawing.pdf
     3D print — as modelled, its −Z face on the bed — PETG, 0.2 mm layers, 20 % grid infill, no supports; front face on the bed.
     Prusa's LCD-cover with the Robot Studio badge and name engraved in the front face (printed face down, as Prusa prints it).
   - 1 × LCD-knob — lcd-knob_x1.stl, lcd-knob_x1.3mf, lcd-knob_x1.step, lcd-knob_x1-drawing.pdf
     3D print — as modelled, its −Z face on the bed — Prusa: 0.2 mm layer height, infill 20 % grid, no supports, PETG.
     Prusa's file LCD-knob.stp (STEP). Prusa prints the extruder parts in black.
   - 1 × LCD-support (left, SD shield) — lcd-support-left-sd-shield_x1.stl, lcd-support-left-sd-shield_x1.3mf, lcd-support-left-sd-shield_x1.step, lcd-support-left-sd-shield_x1-drawing.pdf
     3D print — as modelled, its −Z face on the bed — Prusa: 0.2 mm layer height, infill 20 % grid, no supports, PETG.
     Prusa's file lcd-supports.2.stl (STL, already in print orientation). Prusa prints the extruder parts in black.
   - 1 × LCD-support (right) — lcd-support-right_x1.stl, lcd-support-right_x1.3mf, lcd-support-right_x1.step, lcd-support-right_x1-drawing.pdf
     3D print — as modelled, its −Z face on the bed — Prusa: 0.2 mm layer height, infill 20 % grid, no supports, PETG.
     Prusa's file lcd-supports.1.stl (STL, already in print orientation). Prusa prints the extruder parts in black.
   - 1 × Print-fan-support — print-fan-support_x1.stl, print-fan-support_x1.3mf, print-fan-support_x1.step, print-fan-support_x1-drawing.pdf
     3D print — as modelled, its −Z face on the bed — Prusa: 0.2 mm layer height, infill 20 % grid, no supports, PETG.
     Prusa's file print-fan-support.stp (STEP). Prusa prints the extruder parts in black.
   - 1 × PSU-cover (Delta, Robot Studio) — psu-cover-delta-robot-studio_x1.stl, psu-cover-delta-robot-studio_x1.3mf, psu-cover-delta-robot-studio_x1.step, psu-cover-delta-robot-studio_x1-drawing.pdf
     3D print — as modelled, its −Z face on the bed — PETG, 0.2 mm layers, 20 % grid infill, no supports.
     Prusa's PSU-cover-Delta with the Robot Studio mark engraved on top.
   - 1 × Spool-holder — spool-holder_x1.stl, spool-holder_x1.3mf, spool-holder_x1.step, spool-holder_x1-drawing.pdf
     3D print — as modelled, its −Z face on the bed — Prusa: 0.2 mm layer height, infill 20 % grid, no supports, PETG.
     Prusa's file Spool-holder.stl (STL, already in print orientation). Prusa prints the extruder parts in black.
   - 1 × X-carriage — x-carriage_x1.stl, x-carriage_x1.3mf, x-carriage_x1.step, x-carriage_x1-drawing.pdf
     3D print — as modelled, its −Z face on the bed — Prusa: 0.2 mm layer height, infill 20 % grid, no supports, PETG.
     Prusa's file x-carriage.stl (STL, already in print orientation). Prusa prints the extruder parts in black.
   - 1 × X-carriage-back — x-carriage-back_x1.stl, x-carriage-back_x1.3mf, x-carriage-back_x1.step, x-carriage-back_x1-drawing.pdf
     3D print — as modelled, its −Z face on the bed — Prusa: 0.2 mm layer height, infill 20 % grid, no supports, PETG.
     Prusa's file x-carriage-back.stl (STL, already in print orientation). Prusa prints the extruder parts in black.
   - 1 × X-end-idler — x-end-idler_x1.stl, x-end-idler_x1.3mf, x-end-idler_x1.step, x-end-idler_x1-drawing.pdf
     3D print — as modelled, its −Z face on the bed — Prusa: 0.2 mm layer height, infill 20 % grid, no supports, PETG.
     Prusa's file x-end-idler.stl (STL, already in print orientation). Prusa prints the extruder parts in black.
   - 1 × X-end-motor — x-end-motor_x1.stl, x-end-motor_x1.3mf, x-end-motor_x1.step, x-end-motor_x1-drawing.pdf
     3D print — as modelled, its −Z face on the bed — Prusa: 0.2 mm layer height, infill 20 % grid, no supports, PETG.
     Prusa's file x-end-motor.stl (STL, already in print orientation). Prusa prints the extruder parts in black.
   - 1 × Y-belt-holder — y-belt-holder_x1.stl, y-belt-holder_x1.3mf, y-belt-holder_x1.step, y-belt-holder_x1-drawing.pdf
     3D print — as modelled, its −Z face on the bed — Prusa: 0.2 mm layer height, infill 20 % grid, no supports, PETG.
     Prusa's file y-belt-holder.stp (STEP). Prusa prints the extruder parts in black.
   - 1 × Y-belt-idler — y-belt-idler_x1.stl, y-belt-idler_x1.3mf, y-belt-idler_x1.step, y-belt-idler_x1-drawing.pdf
     3D print — as modelled, its −Z face on the bed — Prusa: 0.2 mm layer height, infill 20 % grid, no supports, PETG.
     Prusa's file y-belt-idler.stp (STEP). Prusa prints the extruder parts in black.
   - 1 × Y-belt-tensioner — y-belt-tensioner_x1.stl, y-belt-tensioner_x1.3mf, y-belt-tensioner_x1.step, y-belt-tensioner_x1-drawing.pdf
     3D print — as modelled, its −Z face on the bed — Prusa: 0.2 mm layer height, infill 20 % grid, no supports, PETG.
     Prusa's file y-belt-tensioner.stp (STEP). Prusa prints the extruder parts in black.
   - 1 × Y-motor-holder — y-motor-holder_x1.stl, y-motor-holder_x1.3mf, y-motor-holder_x1.step, y-motor-holder_x1-drawing.pdf
     3D print — as modelled, its −Z face on the bed — Prusa: 0.2 mm layer height, infill 20 % grid, no supports, PETG.
     Prusa's file y-motor-holder.stp (STEP). Prusa prints the extruder parts in black.
   - 1 × Z-axis-bottom (left) — z-axis-bottom-left_x1.stl, z-axis-bottom-left_x1.3mf, z-axis-bottom-left_x1.step, z-axis-bottom-left_x1-drawing.pdf
     3D print — as modelled, its −Z face on the bed — Prusa: 0.2 mm layer height, infill 20 % grid, no supports, PETG.
     Prusa's file z-axis-bottom.1.stl (STL, already in print orientation). Prusa prints the extruder parts in black.
   - 1 × Z-axis-bottom (right) — z-axis-bottom-right_x1.stl, z-axis-bottom-right_x1.3mf, z-axis-bottom-right_x1.step, z-axis-bottom-right_x1-drawing.pdf
     3D print — as modelled, its −Z face on the bed — Prusa: 0.2 mm layer height, infill 20 % grid, no supports, PETG.
     Prusa's file z-axis-bottom.2.stl (STL, already in print orientation). Prusa prints the extruder parts in black.
   - 1 × Z-axis-top (left) — z-axis-top-left_x1.stl, z-axis-top-left_x1.3mf, z-axis-top-left_x1.step, z-axis-top-left_x1-drawing.pdf
     3D print — as modelled, its −Z face on the bed — Prusa: 0.2 mm layer height, infill 20 % grid, no supports, PETG.
     Prusa's file z-axis-top.1.stl (STL, already in print orientation). Prusa prints the extruder parts in black.
   - 1 × Z-axis-top (right) — z-axis-top-right_x1.stl, z-axis-top-right_x1.3mf, z-axis-top-right_x1.step, z-axis-top-right_x1-drawing.pdf
     3D print — as modelled, its −Z face on the bed — Prusa: 0.2 mm layer height, infill 20 % grid, no supports, PETG.
     Prusa's file z-axis-top.2.stl (STL, already in print orientation). Prusa prints the extruder parts in black.
   3D printing · ASA (3d-print/) — A 3D printer (FDM)
   - 1 × Fan-shroud — fan-shroud_x1.stl, fan-shroud_x1.3mf, fan-shroud_x1.step, fan-shroud_x1-drawing.pdf
     3D print — as modelled, its −Z face on the bed · 0.2 mm layers · 2 walls · 20 % grid infill · no supports — ASA or ABS, 0.2 mm layers, 20 % grid infill, no supports.
     Prusa: the fan-shroud must be printed in ASA or ABS, not PETG or PLA (heat from the heater block). Held by the hotend fan's lower front M3x20 screw with an M3nS nut (kit guide, E-axis step 38).
   Laser cutting · Aluminium 5052 (laser-cut/) — A laser cutter (or water jet, or a router)
   - 1 × Main frame (Z frame) — main-frame-z-frame_x1.dxf, main-frame-z-frame_x1.svg, main-frame-z-frame_x1-drawing.pdf, main-frame-z-frame_x1-drawing.dxf, from sheet 6 mm
     Laser cut — Water jet or laser: outline and every hole from the DXF.
     Deburr
     Finish — Black anodise.
   - 1 × Y carriage — y-carriage_x1.step, y-carriage_x1-drawing.pdf, y-carriage_x1-drawing.dxf, from sheet 3 mm
     Laser cut — Outline, cut-outs, U-bolt slots and holes from MK3v8b.dxf.
     Thread — Tap the nine heatbed holes and the two belt holder holes M3.
     Deburr
     Thickness and alloy assumed; outline and holes from MK3v8b.dxf.
   - 1 × Y-frame front plate — y-frame-front-plate_x1.dxf, y-frame-front-plate_x1.svg, y-frame-front-plate_x1-drawing.pdf, y-frame-front-plate_x1-drawing.dxf, from sheet 6 mm
     Laser cut — Water jet or laser: outline and every hole from the DXF.
     Deburr
     Finish — Black anodise.
     Thickness and alloy assumed: Prusa's DXF gives the outline only. Black anodise.
   - 1 × Y-frame rear plate — y-frame-rear-plate_x1.dxf, y-frame-rear-plate_x1.svg, y-frame-rear-plate_x1-drawing.pdf, y-frame-rear-plate_x1-drawing.dxf, from sheet 6 mm
     Laser cut — Water jet or laser: outline and every hole from the DXF.
     Deburr
     Finish — Black anodise.
     Thickness and alloy assumed: Prusa's DXF gives the outline only. Black anodise.
   Other processes · EN AC-51400-T5 (other/) — As its route says
   - 2 × Extrusion 3030 × 120 — extrusion-3030-120_x2.step, extrusion-3030-120_x2-drawing.pdf, extrusion-3030-120_x2-drawing.dxf, from flat bar 30 × 30 mm (3030 profile per Extrusions.pdf)
     Saw — Cut to 120 mm ±0.15.
     Thread — Tap all four Ø4.2 corner holes M5, 20 mm deep, at both ends.
     Finish — Black anodise.
     Black anodise. Length tolerance ±0.15 mm.
   - 2 × Extrusion 3030 × 205 — extrusion-3030-205_x2.step, extrusion-3030-205_x2-drawing.pdf, extrusion-3030-205_x2-drawing.dxf, from flat bar 30 × 30 mm (3030 profile per Extrusions.pdf)
     Saw — Cut to 205 mm ±0.15.
     Thread — Tap all four Ø4.2 corner holes M5, 20 mm deep, at both ends.
     Finish — Black anodise.
     Black anodise. Length tolerance ±0.15 mm.
   Each part is written in the files its process is made from: a print as STL and 3MF (laid on the bed as it is printed) for the slicer;
   a machined part as STEP, the exact solid a CAM program cuts from; a laser-cut part as its outline, DXF and SVG at 1 : 1.
   -drawing.pdf is the part's drawing — its views, every size from its datum, holes, threads, tolerances, what it is made of and how —
   to make it or check it by hand, and to print; -drawing.dxf is the same drawing for a CAD or CAM program.
   bench-work.txt lists what is done to the parts after the machines — drilled, reamed, tapped, pressed in — and the tools it takes.

3. Program the controllers — 3-program/
   The robot has no controller.

4. Assemble the robot — 4-assemble/
   assembly.txt: the kit of every sub-assembly, in the order they are built.

5. Apps and tools — 5-apps/
   None was made for this robot.
