# The Sledge Track at Birch Fold

A child in a red hat steers a little blue sledge down a snowy village green, runs out on the level and pulls it back uphill. The entire outing fits on one sloping piece of ground, including the path home.

## The miniature

Build a real-time Three.js mini-world in isometric pixel art. Give it a bounded, solid base with finished sides, a readable silhouette and detail on the reverse. Let the miniature fill about three quarters of an uncluttered frame.

Give the green a broad downhill chute, a shallow runout and a separate packed return path climbing behind a low wooden fence. At the top place a small warming hut with a bench. Leave a clear waiting patch at the bottom. Use a few dark birch trunks and a break in the hedge to reveal the climb from behind.

## Daylight and materials

Use low winter sun, blue snow in shade and warm timber by the hut door. Put icy shine only on the packed runners’ tracks. Show a few bounded puffs of fine snow off their outside edges. A flat-light preset should still reveal the slope in the long route of the fence and the darker polished track.

Shape the scene in real 3D. Pick a few light and shade colours per material and leave broad areas of colour so the small silhouettes stay legible in motion.

## The action

Start as the runners tip down over the crest. Let the sledge accelerate, traverse the shallow bend and scrub speed on the flat. The child steps off, takes up the slack towrope and walks the distinct path uphill. Turn the sledge in the wide patch at the hut, remount and regain the opening pose. Reserve real space for both runners and the rope on every turn.

Drive everything from a single deterministic 60-second loop. At the seam match position, orientation, pose and velocity for the camera, people, animals and machinery. Make wind, shadows and any particles or wakes repeat at the same phase. Map the entire swept paths, including limbs and carried gear, to keep bodies clear of scenery and one another.

## Cinematic camera

Open from across the slope so the drop and return path read side by side. Arc round the foot of the hill as the child changes from riding to pulling, then climb visually past the hut to reveal the sledge turning at the top.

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

Watch the towrope when the child first walks away. It should straighten before the sledge moves, stay outside their boots and hang slack again once the runners settle at the top.

## Output

Return only one self-contained HTML file that opens locally and runs offline. Embed the actual Three.js runtime, scene code, shaders, CSS and controls. Generate every mesh, texture, sky and any audio in code from a fixed seed. Use no external assets, CDNs, downloads or companion files. Resize with the window, keep UI text crisp and check two complete laps for clipping, flicker and a visible reset.

DO NOT TOUCH OR LOOK AT ANY FILES OUTSIDE THIS WORKSPACE OR IN ANY OTHER DSH WORKSPACES. DO NOT READ OR COPY CODE FROM ANY OTHER WORKSPACES.