# The Repair Stand on Birch Lane

Outside a neighbourhood cycle shop, a mechanic spins a mustard-yellow bicycle wheel between the fingers of a truing stand. A little red reflector makes every revolution visible from across the street.

## The miniature

Build a real-time Three.js mini-world in isometric pixel art. Give it a bounded, solid base with finished sides, a readable silhouette and detail on the reverse. Let the miniature fill about three quarters of an uncluttered frame.

Build a narrow shop with a recessed repair bay, a flat upstairs window, a brick alley and a rear yard where a delivery bicycle can turn. Give the stand a weighted base, two arms holding the axle and an adjustable feeler near the rim. Put a few clearly shaped tools on the bench and a pump clipped beside the door.

## Daylight and materials

Set the work in clear afternoon light with one side of the black rim outlined against pale shop tiles. Use grouped spoke highlights that remain steady at pixel resolution. An overcast preset makes the red reflector carry the motion cue while the rim casts a softer shadow on the bench.

Shape the scene in real 3D. Pick a few light and shade colours per material and leave broad areas of colour so the small silhouettes stay legible in motion.

## The action

Have the mechanic spin the wheel by hand, withdraw their fingers and lean towards the feeler as the wheel coasts. Slow it to rest at the same reflector angle after an exact number of turns. Keep the axle seated and give the rim a tiny, visible lateral wobble. A courier rides around a separate street-and-alley loop without entering the repair bay.

Drive everything from a single deterministic 60-second loop. At the seam match position, orientation, pose and velocity for the camera, people, animals and machinery. Make wind, shadows and any particles or wakes repeat at the same phase. Map the entire swept paths, including limbs and carried gear, to keep bodies clear of scenery and one another.

## Cinematic camera

Start outside the shop with the wheel almost face on. Rotate past the open side of the repair bay for an edge-on view of the feeler, then show the courier rounding the rear yard before the orbit returns to the storefront.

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

At the edge-on angle, show the gap beside the feeler narrow once per revolution. The mechanic’s fingertips must clear the spokes before the free spin begins.

## Output

Return only one self-contained HTML file that opens locally and runs offline. Embed the actual Three.js runtime, scene code, shaders, CSS and controls. Generate every mesh, texture, sky and any audio in code from a fixed seed. Use no external assets, CDNs, downloads or companion files. Resize with the window, keep UI text crisp and check two complete laps for clipping, flicker and a visible reset.

DO NOT TOUCH OR LOOK AT ANY FILES OUTSIDE THIS WORKSPACE OR IN ANY OTHER DSH WORKSPACES. DO NOT READ OR COPY CODE FROM ANY OTHER WORKSPACES.