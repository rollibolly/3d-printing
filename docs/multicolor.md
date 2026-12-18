# Multi-colour / multi-material prints (single extruder, manual swaps)

The Voron has one extruder and no filament changer, so every colour change is a pause where you swap the spool
by hand. Klipper does the work in `FILAMENT_CHANGE` (alias `M600`, `config/macros/filament.cfg`): pause, park front-center at least 50mm up,
unload, then a dialog in Mainsail/KlipperScreen with **Load** / **Purge more** / **Unload again** / **Resume print**.

Good fits: different colour for the top/bottom layers, text or logos that stand up from a surface, banded prints.
Bad fit: painted parts where colours alternate on the same layer — that's a swap on every layer.

## One-time Orca setup (printer profile "Voron 0.4 nozzle")

Printer settings → **Machine G-code**:

| Field | Value |
|---|---|
| Change filament G-code | `FILAMENT_CHANGE TEMP=[nozzle_temperature[next_extruder]] SLOT=[next_extruder] MATERIAL=[filament_type[next_extruder]]` |
| Color Change G-code | `M600` (Orca's default) |
| Pause G-code | `PAUSE` (already set) |

It must be `FILAMENT_CHANGE`, not `M600 TEMP=...`: Klipper reads parameters of classic M/G commands one
letter at a time, so `M600 TEMP=220` arrives as garbage and the temperature change is lost.

Printer settings → **Multimaterial** → enable **Manual Filament Change**. Orca then skips the `T0`/`T1` commands
(Klipper doesn't know them, a `T1` would stop the print with an error) and runs the Change filament G-code instead.

Save the profile, then run `python scripts/export_orca.py` and commit the updated profile.

## Same filament, different colour (e.g. top layers)

With only one filament in the project Orca has no "Add color change" on the layer slider (clicking the ⊕ on
the handle does nothing; right-click offers only Add pause / Add custom G-code / Jump to layer). Two ways:

- **Quick:** drag the slider to the **first layer of the new colour**, right-click the ⊕ → **Add custom G-code** →
  `M600`. Slice and check that `M600` follows `;LAYER_CHANGE` on that layer. The preview stays one colour.
- **With preview colours:** add a second filament with the new colour (same filament profile is fine), then
  right-click the ⊕ → **Change filament** → Filament 2, and turn off the prime tower (see below). Needs the
  one-time setup above.

For "top couple of layers": choose the first top-surface layer (the preview shows top solid infill in its own
colour). With the default 0.2mm layers and 5 top layers that's 1mm below the top. More top layers in the process
settings give a thicker cap of the new colour.

## Different filaments/materials (e.g. PLA body, PETG top)

1. Add a second filament on the left (the **+** next to Filaments) and pick its profile.
2. Either assign whole objects/parts to filament 2 (right-click the part → Change filament),
   or in the preview: right-click the **+** on the layer slider → **Change filament** → Filament 2.
3. Turn off **Prime tower** in the process settings (Others → Prime tower). `M600` purges by hand, and a tower would be
   printed every layer up to the last change.
4. Print. At the change the dialog shows e.g. `Next: filament 2, PETG, 240C`.
   The old filament is unloaded at its own temperature; Load, Purge more and Resume use the new filament's.

Mixing materials: they need to bond (PLA↔PETG barely does, ABS↔ASA does well), and the bed and chamber stay at the
first filament's settings.

## At the printer when it pauses

1. Wait for the toolhead to park and unload (the tip is shaped in the heatbreak first, ~10 s), then pull the
   old filament out. If the tip has a blob or a string broke off, see Troubleshooting.
2. Cut the new filament's end at an angle, push it into the extruder until it grabs and press **Load**.
3. **Purge more** until the colour is clean (lighter after darker colours needs more).
4. Take the purged strand away with tweezers, wipe the nozzle, then **Resume print**.

Waiting longer than 10 minutes turns the nozzle off; Load or Resume heats it up again.

## Filament runout sensor

The red Stealthburner sensor above the extruder (`[filament_switch_sensor runout]`, see `docs/hardware.md`) ends
up in the same flow: if it runs empty **while printing**, `_FILAMENT_RUNOUT` calls `FILAMENT_CHANGE`, which pauses,
parks, unloads the leftover stub (still held by the CW2 gears, the sensor sits above them) and shows the dialog.
Then continue with the steps above.

- Ignored while paused, idle or during Load/Unload: the change's own unload empties the sensor and must not
  start a second change. Klipper's built-in `pause_on_runout` is off for the same reason.
- **Resume print** refuses while the sensor reads empty: the dialog's button redraws the dialog with a note,
  any other Resume button gets an error (`_FILAMENT_RESUME` / `_FILAMENT_RESUME_HOOK`). `PRINT_START` stops with
  an error if no filament is loaded.
- KlipperScreen (v0.4.7-126) quirks, found in the 2026-12-18 runout test: a popup (`RESPOND` echo or error) that
  arrives while the filament change dialog is open lands behind it and freezes the screen, so every message during
  a change is `RESPOND TYPE=command` (Mainsail console only); and only one line of dialog text is shown.
  Mainsail's own `runout_sensor` check is not used because it shows an error and a dialog at once. If the screen
  freezes anyway: `sudo systemctl restart KlipperScreen` (or Mainsail → power menu); Klipper and the print keep going.
- On/off switch: KlipperScreen → **Sensor / Extrude** (Filament menu, or the print menu), or
  `SET_FILAMENT_SENSOR SENSOR=runout ENABLE=0`. Off skips all of the above, e.g. for a spool you know will run
  out at the very end. Klipper turns it back on at every restart.

## Troubleshooting

**Nothing comes out after Load** (2026-11-27): a blob of the old filament broke off in the short PTFE tube between
the Clockwork 2 and the hotend. Heat to the old filament's temperature, open the extruder latch, pull the new
filament out and push the blob down through the hotend (or remove the tube and push it out). The unload now forms
the tip with cooling moves to prevent this; if tips still come out bulbous or stringy, tune `tip_cooling_position`
and `tip_cooling_length` in `_FILAMENT_VARS`.
