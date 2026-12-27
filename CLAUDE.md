# 32x8 LED Matrix Display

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
(`front`, `back`, `iso`), `without_print_face` empty. `print/step` is not part of this export.

### Settings kept in the Fusion design

- `frontside` and `backside` have a print bed face and the material `PETG` (1.27 g/cm3).
- `_Display_1` to `_Display_4`, `_Display_PCB`, `_Acryl` and `_ESP` are excluded from print.
- Everything except `_Acryl` is visible, screws included. `full.png` shows this from the current view: set an isometric
  view (camera towards +x, -y, +z, z up) and zoom to fit.
- Named views (`fusion_export.py --doc "4 Dot Matrix" views`): `front` and `iso` with the acrylic plate, `back` without.

### After the export

- Look at the pictures, then check `git diff --stat`. A pale slanted veil over a picture is a Fusion display error:
  close the design without saving, open it again and repeat.
- Compare the screws and parts in `README.md` with `fusion_export.py --doc "4 Dot Matrix" bom`.
- If an STL changed, slice it again and update weight and print time in `README.md`.
- The design is kept read-only (limit of 10 editable documents). If you unlock it for a change, save and lock it again.
