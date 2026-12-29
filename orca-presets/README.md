# OrcaSlicer presets

## Ender-3 V3 KE with a 0.2 mm nozzle, for figurines

In `ender3-v3-ke-0.2mm-nozzle/`. OrcaSlicer has a 0.2 mm printer for the KE, but its print settings are the ones of the 0.4 mm nozzle. These fill that gap.

**Install:** in OrcaSlicer, File > Import > Import Configs, and pick all six files. Then choose the printer `KE 0.2 mm brass nozzle`.

| File | For |
|---|---|
| `1-printer-ke-0.2-nozzle.json` | The printer: 0.2 mm nozzle, layers from 0.04 to 0.14 mm |
| `2-process-figurines-0.08mm.json` | The default for figurines: 0.08 mm layers, 4 walls, tree supports |
| `3-process-figurines-0.05mm-max-detail.json` | Faces and small heroes: 0.05 mm layers, about 1.6 times the time |
| `6-process-tall-figures-0.12mm.json` | Figures over about 60 mm: 0.12 mm layers, about two thirds of the time |
| `4-filament-pla-plus-0.2-nozzle.json` | PLA+ at 220 C, flow limited to 2 mm3/s |
| `5-filament-pla-0.2-nozzle.json` | PLA at 215 C, flow limited to 2 mm3/s |

**Support gap (Top Z distance):** 0.265 mm, so the supports are easier to snap off. OrcaSlicer rounds it to whole layers: it leaves 0.24 mm at 0.08 and 0.12 mm layers. For a smoother underside set 0.16.

**After every nozzle change:** heat the nozzle, tighten it hot, run the printer's self-check (Z offset and input shaping), then print one small figure before a long one.

**Do not use** glow, sparkle, marble, wood, carbon or glass filled filament with this nozzle: the particles block it. Matte PLA has filler too, and people report mixed results.

Status: sliced and checked in OrcaSlicer 2.5.4. Not printed yet. Flow limit and pressure advance (0.12) are starting values: calibrate them with OrcaSlicer's Calibration menu.

Starting points: Bambu's 0.2 mm nozzle profiles that ship with OrcaSlicer, slowed down for a printer with a moving bed, and [Bambu's 0.2 mm nozzle FAQ](https://wiki.bambulab.com/en/knowledge-sharing/02-mm-nozzle-FAQ).
