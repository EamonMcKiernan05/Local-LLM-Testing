# The Milk Float at Pear Tree Crossing

A cream electric milk float brakes at a red-and-white crossing gate while a maroon railcar slips past a pear orchard. The little crossing cottage and a stripe of sun on the float’s windscreen give the eye somewhere to wait.

## The miniature

Build a real-time Three.js mini-world in isometric pixel art. Give it a bounded, solid base with finished sides, a readable silhouette and detail on the reverse. Let the miniature fill about three quarters of an uncluttered frame.

Lay a complete railway oval around a low orchard on a rectangular earth cutting. Run the delivery lane across its near straight and back by a small road underpass at the raised far straight. Fit the crossing with a gate on each approach, gatehouses for the pivots, overhead wires, stop lines and a vegetable bed behind the keeper’s cottage.

## Daylight and materials

Use a bright late-summer morning. Pick out bottle caps in crates, pale ballast against brown sleepers and two deliberate shades per orchard crown. Let the overhead wire throw a thin stationary shadow while the moving gates cast wider stripes. An autumn preset warms the leaves while preserving the contrast at the crossing.

Shape the scene in real 3D. Pick a few light and shade colours per material and leave broad areas of colour so the small silhouettes stay legible in motion.

## The action

Bring the float to the stop line before either arm moves. Lower both gates, run the two-car train through on real bogies, then raise the gates only after the tail clears. Send the float past the cottage and through the underpass to its original approach. Give both circuits enough length for visible braking and a continuous return.

Drive everything from a single deterministic 60-second loop. At the seam match position, orientation, pose and velocity for the camera, people, animals and machinery. Make wind, shadows and any particles or wakes repeat at the same phase. Map the entire swept paths, including limbs and carried gear, to keep bodies clear of scenery and one another.

## Cinematic camera

Start on the road side with both the milk float and railcar approaching. Swing behind the cottage as the train clears and let the far side of the orbit reveal the float taking the shaded underpass home.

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

Watch the last coach, gate arm and float in one uncut view. All three should occupy the crossing in sequence, and the descending arm’s shadow should travel across the stopped float.

## Output

Return only one self-contained HTML file that opens locally and runs offline. Embed the actual Three.js runtime, scene code, shaders, CSS and controls. Generate every mesh, texture, sky and any audio in code from a fixed seed. Use no external assets, CDNs, downloads or companion files. Resize with the window, keep UI text crisp and check two complete laps for clipping, flicker and a visible reset.

DO NOT TOUCH OR LOOK AT ANY FILES OUTSIDE THIS WORKSPACE OR IN ANY OTHER DSH WORKSPACES. DO NOT READ OR COPY CODE FROM ANY OTHER WORKSPACES.