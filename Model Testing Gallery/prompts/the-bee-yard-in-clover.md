# The Bee Yard in Clover

A beekeeper lifts one amber frame out of a pale blue hive, tilts it towards the sun and lowers it back into the same slot. At miniature scale the flash of light through empty wax cells should make the action readable.

## The miniature

Build a real-time Three.js mini-world in isometric pixel art. Give it a bounded, solid base with finished sides, a readable silhouette and detail on the reverse. Let the miniature fill about three quarters of an uncluttered frame.

Place four painted timber hives at different setbacks along a low orchard wall. Model the open hive with a rim, frame rests and separated top bars. Add a cloth-covered spare box, a narrow brick standing pad and a patch of clover that thins where boots have worn a path. Keep the foreground low enough to see the hive entrance.

## Daylight and materials

Use late-morning sunshine with pale timber, deep green leaves and just a few patches of honey gold. Move clover heads in the breeze while each feeding bee stays attached to its chosen flower. A thin-cloud preset dims wax transmission first and keeps the darker occupied cells readable.

Shape the scene in real 3D. Pick a few light and shade colours per material and leave broad areas of colour so the small silhouettes stay legible in motion.

## The action

Attach both gloved hands to the frame ears. Lift vertically to clear adjacent bars, inspect both faces with a small wrist turn, then align and lower the frame. Choreograph a few bees on distinct loops from the entrance to particular clover heads and back. Make each briefly land with its wings folded and keep its route clear of the moving frame.

Drive everything from a single deterministic 60-second loop. At the seam match position, orientation, pose and velocity for the camera, people, animals and machinery. Make wind, shadows and any particles or wakes repeat at the same phase. Map the entire swept paths, including limbs and carried gear, to keep bodies clear of scenery and one another.

## Cinematic camera

Open facing the gap between the beekeeper’s arms. Orbit past the wall’s end to reveal the remaining frames in the open box, then face the clover patch as bees return to their own landing board.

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

The amber flash must come from the angle between wax, sun and camera. When the frame goes home its top bar should sit flush with the others and the beekeeper’s gloves should clear the rim.

## Output

Return only one self-contained HTML file that opens locally and runs offline. Embed the actual Three.js runtime, scene code, shaders, CSS and controls. Generate every mesh, texture, sky and any audio in code from a fixed seed. Use no external assets, CDNs, downloads or companion files. Resize with the window, keep UI text crisp and check two complete laps for clipping, flicker and a visible reset.

DO NOT TOUCH OR LOOK AT ANY FILES OUTSIDE THIS WORKSPACE OR IN ANY OTHER DSH WORKSPACES. DO NOT READ OR COPY CODE FROM ANY OTHER WORKSPACES.