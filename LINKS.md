# Customize your Anti-Dashboard

Pick the folder that matches your printed inner grid:

| Layout | Ready-to-print example | Edit on a computer | Label by hand |
| --- | --- | --- | --- |
| 4×4 Original | [Example PDF](4x4-original/Paper-Faceplate.pdf) | [Editable SVG](4x4-original/Editable-Faceplate.svg) | [Blank PDF](4x4-original/Blank-Faceplate.pdf) |
| 2×2 Compact | [Example PDF](2x2-compact/Paper-Faceplate.pdf) | [Editable SVG](2x2-compact/Editable-Faceplate.svg) | [Blank PDF](2x2-compact/Blank-Faceplate.pdf) |
| 2 columns × 4 rows | [Example PDF](2x4-vertical/Paper-Faceplate.pdf) | [Editable SVG](2x4-vertical/Editable-Faceplate.svg) | [Blank PDF](2x4-vertical/Blank-Faceplate.pdf) |

## Make a faceplate

1. Download the SVG for your layout and open it in Inkscape. In GitHub, use **Download raw file** from the SVG’s file page.
2. Select the **Edit tile labels here** layer and use the Text tool to replace the A1-style placeholders with initials or short labels. To use an icon instead, delete the placeholder and import an SVG icon in its place. The optional **Tile guides** layer shows the visible openings so you can center each icon. Keep the art inside its tile and leave the background unprinted so light can shine through.
3. Hide **Tile guides**, then save a copy as PDF. Choose the **Page** export area if prompted. Print on US Letter at **Actual Size (100%)**; check the 50 mm line with a ruler, then cut only around the 67.2 × 68.1 mm outer outline.
4. Update your home automation to match your new labels. The artwork doesn’t change your WLED segment names or mappings; use your layout’s `WLED-preset.txt` and the [shared setup guide](SETUP.md).

## Useful links

- [Material Design Icons (MDI)](https://pictogrammers.com/library/mdi/) — browse and download SVG icons. See [Pictogrammers’ license information](https://pictogrammers.com/docs/general/license/) if redistributing an icon.
- [Inkscape](https://inkscape.org/) — free desktop editor for the faceplate SVG. No account required.
- [WLED Web Installer](https://install.wled.me/) — install WLED on a supported controller.
- [WLED documentation](https://kno.wled.ge/) — matrix setup, segments, and presets.
- [Home Assistant WLED integration](https://www.home-assistant.io/integrations/wled/) — add the panel and control its segments.
