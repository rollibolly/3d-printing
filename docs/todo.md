# Findings / TODO

## Done (2026-09-29 cleanup)
- Split printer.cfg into `hardware/*.cfg` and `macros/{printing,leveling,parking}.cfg`; dropped 250/300mm alternates.
- Folded the EBB sample file into `hardware/toolhead.cfg` (no more duplicated `[fan]`, `[heater_fan hotend_fan]`,
  `[tmc2209 extruder]`; effective values unchanged, extruder stays in spreadCycle).
- Removed KAMP adaptive meshing (was already overridden; native `ADAPTIVE=1` does it) and unused files:
  `clean_nozzle.cfg`, `print_area_bed_mesh.cfg`, `timelapse.cfg`, `KAMP/KAMP_Settings.cfg`, `KAMP/Adaptive_Meshing.cfg`.
- `resonance_tester` probe point -> bed center (175,175); `PRINT_END` parks at rear center of the 350 bed;
  `G32` uses axis limits; `PRINT_START` no longer re-waits for the bed.

## Done (2026-09-29 PRINT_START)
- Material-aware PRINT_START (soak, chamber fans, Smart Park), fans off on PRINT_END/cancel; Orca passes MATERIAL/CHAMBER.
- Heat soak is manual (`HEAT_SOAK` / `CANCEL_HEAT_SOAK`, non-blocking); PRINT_START never soaks.
- `M106` ignores slicer fan indexes (Orca's `M106 P3` used to drive the part fan).

## Done (2026-10-01)
- Removed unused `fan_generic 4W_FAN0` (0 RPM on its tachometer) and the duplicate Moonraker trusted client.

## Done (2026-10-01 lights)
- STATUS_* macros only stop the toolhead's effects (a bare STOP_LED_EFFECTS used to kill the chamber strip too).
- Chamber strip follows printer status (led_effects/chamber_led_effects.cfg); caselight on during prints, off 10 min after.
- can-init.service on the Pi re-runs whenever can0 reappears (host/etc/systemd/system/can-init.service).
- PRINT_END parks 50mm above the bed (or 10mm above a taller print).

## Done (2026-12-18 filament sensor)
- Stealthburner runout sensor on EBB gpio21 (`[filament_switch_sensor runout]`, hardware/toolhead.cfg). Pin from BTT's
  SB2209 RP2040 build guide p.18 (Probe connector) in the local build docs `E:\3D\VORON\EBB\`; pulled out/in to
  confirm polarity. Runout while printing -> `FILAMENT_CHANGE`; RESUME and PRINT_START check for filament.
- KlipperScreen: **Sensor / Extrude** entry (the Extrude panel has the sensor's on/off switch). Details: docs/multicolor.md.

## Open
- Add a chamber thermistor: define `[temperature_sensor chamber]`, set `variable_chamber_sensor: 'chamber'` in
  `_PRINT_VARS`; `HEAT_SOAK CHAMBER=<C>` then waits for the chamber instead of the timer.

## Plan: BoxTurtle 4-colour filament changer (decided 2026-11-27, not bought yet)
Goal is multi-colour only, so a BoxTurtle beats a StealthChanger: 2-tool StealthChanger ~€500-600 for 2 colours
vs BoxTurtle ~€330-380 for 4. Stealthburner + CW2 + Dragon HF stay as they are (CW2 still extrudes; the box only
feeds/retracts filament). A StealthChanger remains possible later (SB moves over as tool 0) if multi-material is wanted.

Shopping list (Nov 2026 prices, check VAT/shipping before ordering):
- Formbot BoxTurtle AFC kit (chosen 2026-11-27; the Voron is a Formbot kit too): US$219 on the Black Friday page
  (US$229.44 regular), ships from China/US/Czech. Listing: https://formbot3d.com/products/armoredturtle-boxturtle-afc-kit-ams-mmu-style-automated-filament-changer-for-klipper-diy-3d-printers?VariantsId=11117
  No printed parts. Formbot also sells the printed parts and an enclosure separately.
  Kit BOM (from the listing photo): AFC-Lite board + 4x TMC2209, 4x NEMA14 pancake lane motors + 4 BMG gear kits,
  4x N20 respool motors, 6x D2F-L + 5x D2HW-C201H switches, 4x WS2812 LED PCBs, 3010 5 V fan, 2020 frame,
  MR63ZZ/MR148ZZ bearings, 8x 6x3 magnets (buffer), 22x ECAS04, 1 m each of 4x3 and 4x2 PTFE, PMMA panel,
  data cable, fasteners/inserts. Listing says FilamATrix hardware is included, but no blade is on the BOM: check.
- Printed parts: print ~1-1.5 kg ABS/ASA (€25-40), or buy Formbot's printed-parts set.
- Extra 4x2 PTFE (2-3 m) for the box -> toolhead run: the kit's 1 m won't reach on a 350. €5-15.
- 24 V power wiring to the AFC-Lite (from the printer PSU) and a USB route to the Pi.
- Purge bucket + nozzle brush €5-10.
- Optional: LDO enclosure kit €210-240, or West3D "Gold Edition" bundle (kit + enclosure + LEDs + BT-IO) ~€435.

Setup steps once parts arrive:
- Print + build the BoxTurtle; fit FilamATrix on the Stealthburner; mount the cutter pin at the edge of travel.
- Power the AFC-Lite from 24 V (check PSU headroom); connect it to the Pi (USB or CAN).
- Install the AFC Klipper add-on; configure lanes, cutter pin position/push distance, purge + brush wipe.
- The toolhead runout sensor (gpio21) can become AFC's toolhead filament sensor; drop `[filament_switch_sensor runout]`
  and the runout hooks (`_FILAMENT_RUNOUT`, `runout_sensor` in `_CLIENT_VARIABLE`, the PRINT_START check) then.
- Orca: set flush volumes (old colour + leftover stub below the cut) / prime tower; keep M600 as manual fallback.
