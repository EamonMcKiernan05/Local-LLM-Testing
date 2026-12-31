# The Lift at Gull Steps

Two little cliff-railway cars pass nose to nose above a strip of beach. The cream car has red doors and the other has a blue roof. From the opening view, a single glance should explain where each one is going.

## The miniature

Build a real-time Three.js mini-world in isometric pixel art. Give it a bounded, solid base with finished sides, a readable silhouette and detail on the reverse. Let the miniature fill about three quarters of an uncluttered frame.

Cut a steep wedge of chalk from promenade level to a grassy cliff top. Give each parallel track a lower buffer stop and a small timber upper station. Build the squat winding house behind the upper canopy, a zigzag set of public steps on the flank and a green kiosk at the bottom. Step the exposed chalk in broad shelves with small bands of flint.

## Daylight and materials

Low morning sun catches the bright doors just before the cars pass into the cliff shadow. Keep a small swell moving along the shingle and send gusts from the exposed cliff grass down to the kiosk flag. In the cooler overcast preset, the red and blue cars must still be easy to tell apart.

Shape the scene in real 3D. Pick a few light and shade colours per material and leave broad areas of colour so the small silhouettes stay legible in motion.

Build all visible water as one fixed, connected, indexed mesh. Weld neighbouring vertices, carry the surface under the banks even at the deepest trough and finish any exposed cut face on that same object. Keep its footprint and world transform fixed. Animate waves, foam and wakes on that surface, with zero visible gaps at the shore or within the water.

## The action

Start with one car at each landing. Close their gates, let both ease away on the counterbalanced cable, cross midway, stop level with the opposite platforms, and run the return service. Keep the passenger floors horizontal on their inclined chassis. Tie both travel distances and the top sheave angle to the same cable displacement.

Drive everything from a single deterministic 60-second loop. At the seam match position, orientation, pose and velocity for the camera, people, animals and machinery. Make wind, shadows and any particles or wakes repeat at the same phase. Map the entire swept paths, including limbs and carried gear, to keep bodies clear of scenery and one another.

## Cinematic camera

Open looking across the slope so the two tracks separate clearly. Carry the orbit behind the upper winding house to reveal the sheave through an open side, then round the seaward face where the cars exchange heights.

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

At mid-slope the cars should briefly appear side by side with a strip of grass visible between them. At both stops, check sill height, gate clearance and the cable entering its actual sheave.

## Output

Return only one self-contained HTML file that opens locally and runs offline. Embed the actual Three.js runtime, scene code, shaders, CSS and controls. Generate every mesh, texture, sky and any audio in code from a fixed seed. Use no external assets, CDNs, downloads or companion files. Resize with the window, keep UI text crisp and check two complete laps for clipping, flicker and a visible reset.

DO NOT TOUCH OR LOOK AT ANY FILES OUTSIDE THIS WORKSPACE OR IN ANY OTHER DSH WORKSPACES. DO NOT READ OR COPY CODE FROM ANY OTHER WORKSPACES.