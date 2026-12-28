# 32x8 LED Matrix Display

## Where the files come from

| Files | Source |
| ----- | ------ |
| `print/stl`, `print/png`, `print/zsb`, `print/rendering` | Fusion design `4 Dot Matrix`, [AutoExporter](#exporting-the-print-files) |
| `print/step` | Fusion design `4 Dot Matrix`, [STEP export](#step-files) |
| `print/assembly.gif` | Fusion design `4 Dot Matrix`, storyboard `Drehbuch1` in the workspace *Animation*, [video](#assembly-animation) |
| `print/fusion_export.f3z` | Fusion design `4 Dot Matrix`, *File > Export*, type *f3z* |
| `print/photos` | photos |
| `schematics` | made by hand |

After a change of the design, renew all files that come from it.

## Exporting the print files

The files in `print/stl`, `print/png`, `print/zsb` and `print/rendering` are generated from the Fusion design
`4 Dot Matrix` with the [AutoExporter](https://github.com/Smengerl/fusion-exporter), expected next to this repository.
Never edit them by hand. **Whenever something changes in Fusion that shows in a part or a picture, export again.**

With `4 Dot Matrix` open and active in Fusion, run from the root of this repository:

```bash
../fusion-exporter/fusion_export.py --doc "4 Dot Matrix" export --out print \
    --width 800 --height 600 --visual shaded_edges \
    --render-width 842 --render-height 632
```

Expected result: 2 STL files and part pictures (`frontside`, `backside`), `print/zsb/full.png`, 3 renderings
(`front`, `back`, `iso`), `without_print_face` empty.

### Settings kept in the Fusion design

- `frontside` and `backside` have a print bed face and the material `PETG` (1.27 g/cm3).
- `_Display_1` to `_Display_4`, `_Display_PCB`, `_Acryl` and `_ESP` are excluded from print.
- Everything except `_Acryl` is visible, screws included. `full.png` shows this from the current view: set an isometric
  view (camera towards +x, -y, +z, z up) and zoom to fit.
- All screw holes that cut a thread are M3x0.5 (2.53 mm). A hole feature with a thread takes its diameter from the thread:
  change the thread, not the diameter.
- Bought parts, simplified: `_ESP` is the 30 pin ESP32 board from the parts list, without pin headers. In `_Display_1` to
  `_Display_4` the bodies `LEDs_an` and `LEDs_aus` show the time 18:46. Chips and solder pins of the LED matrix
  (`..._angenommen`) have usual, not measured sizes. The connector of the matrix is not modelled.
- `_Acryl` has the appearance of tinted glass.
- Named views (`fusion_export.py --doc "4 Dot Matrix" views`): `front` and `iso` with the acrylic plate, `back` without.

### After the export

- Look at the pictures, then check `git diff --stat`. A pale slanted veil over a picture is a Fusion display error:
  close the design without saving, open it again and repeat.
- Compare the screws and parts in `README.md` with `fusion_export.py --doc "4 Dot Matrix" bom`.
- If an STL changed, slice it again and update weight and print time in `README.md`.
- The design is kept read-only (limit of 10 editable documents). If you unlock it for a change, save and lock it again.

## Assembly animation

`print/assembly.gif` is the storyboard `Drehbuch1` of the design (21 s, 800 x 600), published as a video and converted to GIF.
It follows the assembly steps in `README.md`: if a step changes there, change the storyboard too.

1. Open `4 Dot Matrix` and switch to the workspace *Animation*.
2. Switch view recording **on** (*View*), otherwise the video ignores the camera moves. While it is on, do not zoom, pan or
   orbit: each move is recorded.
3. *Publish > Publish Video*: current storyboard, 800 x 600. Save as MP4 on the computer, outside this repository.
4. Convert it from the root of this repository, with the path of the video instead of `matrix.mp4`:

   ```bash
   ffmpeg -y -i matrix.mp4 -vf "fps=10,split[a][b];[a]palettegen=max_colors=64:stats_mode=full[p];[b][p]paletteuse=dither=none:diff_mode=rectangle" -loop 0 print/assembly.gif
   ```

5. Close the design without saving.

## STEP files

Not part of the AutoExporter. In Fusion, right-click the component `frontside` or `backside` > *Export*, type *STEP*, name
`frontside.step` / `backside.step`.
