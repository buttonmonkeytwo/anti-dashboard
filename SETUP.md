# Common setup: all three layouts

All versions use the same outer case, back plate and **8×8 addressable RGB matrix (64 LEDs)**. Only the inner grid, paper insert and WLED preset change. The 2×4 is **two columns and four rows**, with wide tiles; it does not need a different LED panel.

## 1. Print and assemble
Choose one layout folder. Print its case, grid and back plate, either as three STLs or as the provided 3MF models. Use 100% size and turn auto-orient off. The meshes are already oriented: case front rim down, grid small openings down, back plate flat outside face down. Start with supports off and check your sliced preview. Dry-fit the case, paper, grid, LED panel and back plate before fastening. The LEDs face the paper through the grid.

Print the layout's `Paper-Faceplate.pdf` on US Letter at **Actual Size / 100%**. Verify the 50 mm reference line, then trim only the outer rectangle (**67.2 mm wide × 68.1 mm high**). Label the blank tiles before assembly. Solid black text on plain white paper leaves most of each tile open for the light.

## 2. Set up WLED
- Install a WLED build with 2D matrix support. In **LED Preferences**, set the correct LED type, data GPIO and count (**64**) for the hardware actually wired. Set a conservative current limit appropriate to your power supply and wiring. The software limit is an estimate, not overcurrent protection.
- Under **2D Configuration**, set one **8 wide × 8 high** panel. Set start corner/direction and serpentine to match your physical matrix. This is the same for all three versions.
- Begin with a single default full-panel segment. If switching layouts on an existing device, back up your config and presets first, and remove the old extra segments in WLED before loading the new layout. Do not apply this to a device whose layout you intend to keep.
### Load the dark boot layout

1. Open your layout folder and copy the entire contents of its `WLED-preset.txt`. This **is** the dark boot preset. It saves the tile boundaries, keeps the master power on and leaves every tile off; it does not change the wiring or matrix orientation.
2. In WLED, go to **Presets → + Preset**. Pick an unused slot, name it **Dark Boot Layout**, turn off **Use current state** (or **Overwrite with state**), then paste the file into **API command**. Save and note the slot number.
3. Select **Dark Boot Layout** once to apply it. The LEDs should be dark. Confirm the expected tile count in **Segments**: 16 for 4×4, 4 for 2×2, or 8 for two columns × four rows.
4. In **Config → LED & Hardware** (called **LED Preferences** on older versions), find **Power up → Apply preset at boot**. Enter your Dark Boot Layout slot number, leave **Turn LEDs on after power up/reset** enabled, and save. If the preset editor offers **Apply at boot**, checking it on the layout preset sets the same slot.
5. Restart WLED when ready and check that the panel is dark, the tiles are still listed, and **Main** is on in Home Assistant. Turn on one tile to verify it responds, then turn that tile back off.

### Optional: test the corners

Save `WLED-corner-test.txt` in a **different** unused preset slot using the same import steps. Run it manually: red top left, green top right, blue bottom left, yellow bottom right. Reapply **Dark Boot Layout** to clear it. Never assign the corner test slot to **Apply preset at boot**.

## 3. Add Home Assistant
Add the WLED device using the WLED integration. Keep the panel-wide **Main** light on; control tile entities individually. The first tile, A1, can appear under the device name instead of Segment 0. If you rename the tile entities, change the display name and leave the entity IDs alone. On a controller already in HA, confirm only the intended segment entities are present and refresh the WLED integration if necessary.

In the Home Assistant visual automation editor, start with one harmless test: use a contact sensor as the trigger, turn one selected tile red when it opens, and turn that tile off when it closes. Check that no other tile changes. Then assign the remaining tiles to whatever you actually want to see. No YAML is required for this setup.

[WLED preset documentation](https://kno.wled.ge/features/presets/) · [WLED JSON API](https://kno.wled.ge/interfaces/json-api/) · [Home Assistant WLED integration](https://www.home-assistant.io/integrations/wled/)
