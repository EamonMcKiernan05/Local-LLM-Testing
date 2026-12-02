# The Bakery Blind on Market Street

The last turn of a brass crank draws a striped awning over the trays outside a corner bakery. For a moment three currant buns still sit in a narrow bar of sunlight. Make the moving edge of shade the main event.

## The miniature

Build a real-time Three.js mini-world in isometric pixel art. Give it a bounded, solid base with finished sides, a readable silhouette and detail on the reverse. Let the miniature fill about three quarters of an uncluttered frame.

Build the corner shop, a short stretch of pavement and its back delivery yard as a single city parcel. Recess the door, set the shop window deep enough for a bread rack and give the blind a roller, articulated arms and a scalloped valance. On the reverse side, show the brick party wall, yard gate and a drainpipe fixed with iron brackets.

## Daylight and materials

Choose warm morning light oblique to the shopfront. Limit the stripes to faded raspberry and linen, with a cool blue accent on the delivery door. Use a slight periodic lift at the valance. A cloudier preset softens its moving shadow and lets the brass handle stand out against the paint.

Shape the scene in real 3D. Pick a few light and shade colours per material and leave broad areas of colour so the small silhouettes stay legible in motion.

## The action

Have the baker turn the crank to extend the blind, pause to straighten a tray, then retract it. Derive both elbow joints and the roll diameter from the same deployment distance so the cloth stays attached. A newspaper carrier wheels a bicycle around the block and through the open yard lane, clear of the awning and customers.

Drive everything from a single deterministic 60-second loop. At the seam match position, orientation, pose and velocity for the camera, people, animals and machinery. Make wind, shadows and any particles or wakes repeat at the same phase. Map the entire swept paths, including limbs and carried gear, to keep bodies clear of scenery and one another.

## Cinematic camera

Begin at the sunny pavement corner, turn past the end of the awning to expose its folding arms in profile, then round the yard as the carrier comes through the gate. Finish on the same three buns.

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

At half extension, the leading spar must stay parallel to the roller and its shadow must advance across the actual tray. The baker’s wrist should remain on the rotating handle.

## Output

Return only one self-contained HTML file that opens locally and runs offline. Embed the actual Three.js runtime, scene code, shaders, CSS and controls. Generate every mesh, texture, sky and any audio in code from a fixed seed. Use no external assets, CDNs, downloads or companion files. Resize with the window, keep UI text crisp and check two complete laps for clipping, flicker and a visible reset.