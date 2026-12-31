# Sunday at the Tether Boat Pond

In a small municipal park, a varnished model hydroplane circles a brass pylon in a round boating pond. The near-side pass should give a clear flash of a red hull, white wake and the fine line that sets its radius.

## The miniature

Build a real-time Three.js mini-world in isometric pixel art. Give it a bounded, solid base with finished sides, a readable silhouette and detail on the reverse. Let the miniature fill about three quarters of an uncluttered frame.

Make a shallow concrete bowl with one continuous water surface, a chipped coping, a clubhouse bench and a wooden launching step. Set an upright pylon on a submerged base at the centre. Run a visible tether from a rotating eye to a real eyelet on the boat. Keep the step outside the racing circle.

## Daylight and materials

Use chestnut-green grass and pale warm concrete under a high afternoon sun. Let reflected sky dominate the far side while shallow water reveals the worn bottom near the launch. The breezier preset adds small diagonal ripples underneath the circular wake. Generate both from world position and the boat’s recent route.

Shape the scene in real 3D. Pick a few light and shade colours per material and leave broad areas of colour so the small silhouettes stay legible in motion.

Build all visible water as one fixed, connected, indexed mesh. Weld neighbouring vertices, carry the surface under the banks even at the deepest trough and finish any exposed cut face on that same object. Keep its footprint and world transform fixed. Animate waves, foam and wakes on that surface, with zero visible gaps at the shore or within the water.

## The action

Give the hydroplane several whole laps at a steady speed. Lean it slightly into the turn, let the tether stay taut and make its wake trail the stern around the curve. A timekeeper raises a stopwatch at a chosen pass, tracks the boat with their head and returns the watch to their lap. Keep spectators behind the coping.

Drive everything from a single deterministic 60-second loop. At the seam match position, orientation, pose and velocity for the camera, people, animals and machinery. Make wind, shadows and any particles or wakes repeat at the same phase. Map the entire swept paths, including limbs and carried gear, to keep bodies clear of scenery and one another.

## Cinematic camera

Open over the launching step as the boat passes side on. Sweep round the pond towards the timekeeper to show the circle flatten in perspective, then reveal the pylon’s turning eye against the bright water on the return.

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

Track one patch of wake after the boat has left it. It should spread and fade at that place in the pond. Across the loop seam the wake from the previous pass must already exist.

## Output

Return only one self-contained HTML file that opens locally and runs offline. Embed the actual Three.js runtime, scene code, shaders, CSS and controls. Generate every mesh, texture, sky and any audio in code from a fixed seed. Use no external assets, CDNs, downloads or companion files. Resize with the window, keep UI text crisp and check two complete laps for clipping, flicker and a visible reset.

DO NOT TOUCH OR LOOK AT ANY FILES OUTSIDE THIS WORKSPACE OR IN ANY OTHER DSH WORKSPACES. DO NOT READ OR COPY CODE FROM ANY OTHER WORKSPACES.