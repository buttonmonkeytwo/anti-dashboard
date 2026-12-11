# Common setup: all three layouts

All versions use the same outer case, back plate and **8×8 addressable RGB matrix (64 LEDs)**. Only the inner grid, paper insert and WLED preset change. The 2×4 is **two columns and four rows**, with wide tiles; it does not need a different LED panel.

## 1. Print and assemble
Choose one layout folder. Print its case, grid and back plate, either as three STLs or as the provided 3MF models. Use 100% size and turn auto-orient off. The meshes are already oriented: case front rim down, grid small openings down, back plate flat outside face down. Start with supports off and check your sliced preview. Dry-fit the case, paper, grid, LED panel and back plate before fastening. The LEDs face the paper through the grid.

Print the layout's `Paper-Faceplate.pdf` on US Letter at **Actual Size / 100%**. Verify the 50 mm reference line, then trim only the outer rectangle (**67.2 mm wide × 68.1 mm high**). Label the blank tiles before assembly. Solid black text on plain white paper leaves most of each tile open for the light.

## 2. Set up WLED
- Install a WLED build with 2D matrix support. In **LED Preferences**, set the correct LED type, data GPIO and count (**64**) for the hardware actually wired. Set a conservative current limit appropriate to your power supply and wiring. The software limit is an estimate, not overcurrent protection.
- Under **2D Configuration**, set one **8 wide × 8 high** panel. Set start corner/direction and serpentine to match your physical matrix. This is the same for all three versions.
- Begin with a single default full-panel segment. If switching layouts on an existing device, back up your config and presets first, and remove the old extra segments in WLED before loading the new layout. Do not apply this to a device whose layout you intend to keep.
- In **Presets**, create a new preset in an unused slot. Turn off **Use current state** (also called **Overwrite with state**), paste the entire contents of this layout's `WLED-preset.txt` into **API command**, and save. Activate the saved preset once. It defines your tile boundaries; it does not set wiring or matrix orientation.
- The layout preset initializes all tiles dark at low master brightness. For a visual check, create a separate temporary preset from `WLED-corner-test.txt` using the same steps. Verify red top left, green top right, blue bottom left, yellow bottom right as you face the display. Reapply the layout preset to clear the test. Set **Apply preset at boot** to the layout slot, not the test slot, and verify after a reboot.

## 3. Add Home Assistant
Add the WLED device using the WLED integration. Keep the panel-wide **Main** light on; control tile entities individually. The first tile, A1, can appear under the device name instead of Segment 0. If you rename the tile entities, change the display name and leave the entity IDs alone. On a controller already in HA, confirm only the intended segment entities are present and refresh the WLED integration if necessary.

In the Home Assistant visual automation editor, start with one harmless test: use a contact sensor as the trigger, turn one selected tile red when it opens, and turn that tile off when it closes. Check that no other tile changes. Then assign the remaining tiles to whatever you actually want to see. No YAML is required for this setup.

[WLED preset documentation](https://kno.wled.ge/features/presets/) · [WLED JSON API](https://kno.wled.ge/interfaces/json-api/) · [Home Assistant WLED integration](https://www.home-assistant.io/integrations/wled/)
