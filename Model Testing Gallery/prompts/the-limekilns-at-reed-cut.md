# The Limekilns at Reed Cut

Make a short canal cutting where a pair of disused limekilns is built into the bank. A narrowboat leaves its timber landing and the red band around its cabin passes twice through the dark reflections of the kiln mouths.

## The miniature

Build a real-time Three.js mini-world in isometric pixel art. Give it a bounded, solid base with finished sides, a readable silhouette and detail on the reverse. Let the miniature fill about three quarters of an uncluttered frame.

Face the bank with irregular pale limestone and two brick-lined draw arches blackened towards the back. Let grass grow over the kiln crowns and old iron rails end at a fenced loading lip. Form a broad winding hole in the canal opposite the arches and a small timber landing beside it. Show the masonry thickness from the grassy side as well as the water.

## Daylight and materials

Use clear sun just above the tree line. The wet lower stones are green-grey and the dry capstones almost cream. Make the canal calmer under the reeds and rougher where it opens into the turning basin. A breezier preset breaks the reflection under the near arch as the bow wave reaches it.

Shape the scene in real 3D. Pick a few light and shade colours per material and leave broad areas of colour so the small silhouettes stay legible in motion.

Build all visible water as one fixed, connected, indexed mesh. Weld neighbouring vertices, carry the surface under the banks even at the deepest trough and finish any exposed cut face on that same object. Keep its footprint and world transform fixed. Animate waves, foam and wakes on that surface, with zero visible gaps at the shore or within the water.

## The action

The boat eases away, steers round the open winding hole and comes gently alongside the original landing facing the same way. Size the basin for the entire hull and rudder. Move the steerer’s hand with the tiller, delay stern swing slightly, and let the fenders take the final contact. A walker makes a separate short circuit on the bank.

Drive everything from a single deterministic 60-second loop. At the seam match position, orientation, pose and velocity for the camera, people, animals and machinery. Make wind, shadows and any particles or wakes repeat at the same phase. Map the entire swept paths, including limbs and carried gear, to keep bodies clear of scenery and one another.

## Cinematic camera

Open from the towpath side with both arch mouths visible over the boat. Circle up behind the loading lip to reveal the two kiln crowns, then come back along the open water so the red cabin stripe crosses their reflections again.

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

The rudder must clear the reeds throughout the turn. At the landing the hull settles against the fenders while the wake keeps travelling along the same continuous canal surface.

## Output

Return only one self-contained HTML file that opens locally and runs offline. Embed the actual Three.js runtime, scene code, shaders, CSS and controls. Generate every mesh, texture, sky and any audio in code from a fixed seed. Use no external assets, CDNs, downloads or companion files. Resize with the window, keep UI text crisp and check two complete laps for clipping, flicker and a visible reset.

DO NOT TOUCH OR LOOK AT ANY FILES OUTSIDE THIS WORKSPACE OR IN ANY OTHER DSH WORKSPACES. DO NOT READ OR COPY CODE FROM ANY OTHER WORKSPACES.