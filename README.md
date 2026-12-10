# The Anti-Dashboard

A glanceable smart-home status display. No screen required. On the standard layout, sixteen 2×2 tiles share one 8×8 LED matrix. A dark tile means there’s nothing to check.

## Parts

- 8×8 addressable RGB matrix (the prototype used WS2812-compatible LEDs)
- WLED-compatible ESP32 controller and a suitable USB power setup
- Printed outer case, inner grid and back plate
- Paper faceplate, printed at actual size (100%)

## Print and assemble

1. Import the print-ready models in millimetres. The case and grid already have their intended bed faces down; do not flip them in the slicer.
2. Dry-fit the grid, paper and LED board. From the front: case opening, paper, grid, LEDs facing the paper, then the back plate. Keep wires clear of the cover and avoid pinching the USB lead.
3. Use your own controller pin and wiring settings. In WLED set up the panel as 8×8, then test the corners to confirm origin and direction before assigning tiles.

## Start with one tile

Set up the top-left 2×2 tile in WLED and verify that only its four pixels illuminate. Add the WLED integration in Home Assistant and choose that segment in a test automation. For example, use your own contact sensor: open → red; closed → off. Expand to the other tiles after that test works.

Use the downloadable worksheet to plan labels and tile behavior locally. Keep device addresses, credentials, entity IDs and person/location data in your own setup, not in this repository.

## Release status

Private working draft. Physical reprint, assembly photos and license choice are pending. Native CAD is not linked here.
