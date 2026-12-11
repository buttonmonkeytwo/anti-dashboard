# 2×4 Vertical

**2 columns × 4 rows** · 8 independent WLED tiles · 4 × 2 LEDs per tile on the same 8×8 physical panel.

Prototype: physical fit and light bleed have not been tested.

For printed labels, try short words like WASHER or DOOR inside each wide tile. For a four-status layout, use the left tile of each row for the light and the right for its unlit printed label. [Example labelled faceplate](Paper-Faceplate-Label-Example.pdf).

- [Models](models/): print one case, grid and back plate. Choose either STL or 3MF, not both.
- [Paper faceplate](Paper-Faceplate.pdf): print at 100%.
- [WLED preset](WLED-preset.txt): copy the entire JSON into the WLED preset's **API command** box.
- [WLED corner test](WLED-corner-test.txt): create a separate temporary preset to verify alignment.
- [Shared setup guide](../SETUP.md): print, wire, configure WLED and set up the first Home Assistant tile. Same steps for all three versions.

Tile names start at **A1** in the upper left and advance across, then down.
