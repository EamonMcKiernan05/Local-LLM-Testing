# The Hilltop Pigeon Loft

A fancier opens the sliding hatch of a pigeon loft built over a row of terraced back gardens. Five birds lift into sunlight, bank above the chimneys and drop one by one onto their original landing pegs.

## The miniature

Build a real-time Three.js mini-world in isometric pixel art. Give it a bounded, solid base with finished sides, a readable silhouette and detail on the reverse. Let the miniature fill about three quarters of an uncluttered frame.

Cut out three narrow gardens and the backs of two brick houses. Give the loft a sloped felt roof, mesh-fronted panels, little landing pegs and a pale sliding hatch. A greenhouse frame and a stripe of washing low in the neighbouring garden establish height. Reserve a clear flight lane over the roofs.

## Daylight and materials

Use clear evening sun behind pale chimney pots. Keep the roofs warm umber and vary the birds from slate to cream so each silhouette survives the pixel treatment. A high-cloud preset softens the underwing flashes while the bird shadows remain legible on the cream plaster below.

Shape the scene in real 3D. Pick a few light and shade colours per material and leave broad areas of colour so the small silhouettes stay legible in motion.

## The action

Give each pigeon its own closed circuit, wingbeat phase and landing peg. Stagger their departures. Let the turn propagate through the group so five pale underwings flash in succession. Fold the wings only after contact and draw the hatch shut after the last bird settles. Guide the fancier’s hands along the hatch rail.

Drive everything from a single deterministic 60-second loop. At the seam match position, orientation, pose and velocity for the camera, people, animals and machinery. Make wind, shadows and any particles or wakes repeat at the same phase. Map the entire swept paths, including limbs and carried gear, to keep bodies clear of scenery and one another.

## Cinematic camera

Open square to the loft on a slight diagonal. Let the orbit rise enough for the far side to show birds against the gardens below, then bring the roofline back behind them as they flare for the pegs.

Start with **Cinematic** on. Make one smooth 360° orthographic orbit per loop, aimed at the main action with the entire base inside the frame. Shape the elevation to the sightlines above and match the opening bearing, height and speed at the seam. Allow damped manual orbit and zoom, a smooth return to Cinematic, **Pause**, **Reset View** and a small control for the alternate conditions.

## Pixel controls

Put these controls in a crisp HTML panel above the canvas, usable by mouse, touch and keyboard. Apply changes immediately, even while paused. Keep the same camera position and animation phase so the viewer can compare the same frame.

- **Pixel Size** — Give the slider whole steps from 1× to 8×, starting at 4×. Use `[` for finer pixels and `]` for coarser ones. Divide the drawing-buffer width and height by the chosen factor, round down, and enlarge the result with nearest-neighbour sampling. Show the actual internal resolution and scale beside the slider and update them on resize.
- **Pixels / Smooth** (`P`) — Start in Pixels. Smooth bypasses the pixel pass and renders at full resolution with antialiasing. Switching back restores the chosen pixel size and dither setting.
- **Dither** (`D`) — Start on. Toggle stable ordered dithering independently of pixel size so the viewer can see the pattern appear or disappear in a shaded area.
- **Quality** (`Q`) — Cycle Auto, High and Low. Display the active tier and adjust shadow or effect quality independently of the selected pixel size.
- **Hide controls** (`H`) — Hide and restore the panel. Provide a small way to reopen it on a touch screen.

Pause a 1920×1080 view with the same-size drawing buffer. Moving from 4× to 2× should change the readout from `480×270 @4×` to `960×540 @2×`. Switch to Smooth, then back to Pixels. The same shot should return at 2× with the UI text still sharp.

## What to check

One white pigeon should be recognisable from takeoff to landing. Its wingtips must miss the eaves, drying line and neighbouring birds even where their silhouettes overlap from the camera.

## Output

Return only one self-contained HTML file that opens locally and runs offline. Embed the actual Three.js runtime, scene code, shaders, CSS and controls. Generate every mesh, texture, sky and any audio in code from a fixed seed. Use no external assets, CDNs, downloads or companion files. Resize with the window, keep UI text crisp and check two complete laps for clipping, flicker and a visible reset.

DO NOT TOUCH OR LOOK AT ANY FILES OUTSIDE THIS WORKSPACE OR IN ANY OTHER DSH WORKSPACES. DO NOT READ OR COPY CODE FROM ANY OTHER WORKSPACES.