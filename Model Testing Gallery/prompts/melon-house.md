# The Melon House at Noon

An old kitchen garden has a long lean-to glasshouse against a sunny brick wall. As a gardener turns a handwheel, three roof lights rise together and a moving bar of sunshine travels across melons hanging in their nets.

## The miniature

Build a real-time Three.js mini-world in isometric pixel art. Give it a bounded, solid base with finished sides, a readable silhouette and detail on the reverse. Let the miniature fill about three quarters of an uncluttered frame.

Build two unequal glass bays, an outside gravel path and a short return wall sheltering an espaliered pear. Grow melon vines on real strings inside. Let the viewer see a bench, fruit slings and the overhead shaft from opposite sides. Whitewash a broad stripe on each roof light for shade. Leave the rest of the glazing thin and lightly reflective.

## Daylight and materials

Choose warm noonday light with cool vine shadows and small uneven bright facets in the old panes. Give the creased fruit nets a visible pattern against the melons. A hazier daylight preset broadens these highlights while preserving an open view through both glass walls.

Shape the scene in real 3D. Pick a few light and shade colours per material and leave broad areas of colour so the small silhouettes stay legible in motion.

## The action

Drive the roof lights from the handwheel through one shaft and three linked opening arms. Hold them open while nearby leaves stir, then wind them back down until their bottom edges sit on the glazing bars. The gardener’s hands follow the wheel. A loose plant label turns on its thread in the incoming breeze and settles when the vents close.

Drive everything from a single deterministic 60-second loop. At the seam match position, orientation, pose and velocity for the camera, people, animals and machinery. Make wind, shadows and any particles or wakes repeat at the same phase. Map the entire swept paths, including limbs and carried gear, to keep bodies clear of scenery and one another.

## Cinematic camera

Begin at the gable, looking along the three rising roof lights. Circle towards the brick end to show the pears against their trained wires and come back along the glass face where the shifting strip of sun crosses the hanging fruit.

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

At half lift, check all three hinge axes and the shaft bearings. End with the vents seated, the vine strings clear of the mechanism and the moving sunlight consistent with the angle of the actual glass and frames.

## Output

Return only one self-contained HTML file that opens locally and runs offline. Embed the actual Three.js runtime, scene code, shaders, CSS and controls. Generate every mesh, texture, sky and any audio in code from a fixed seed. Use no external assets, CDNs, downloads or companion files. Resize with the window, keep UI text crisp and check two complete laps for clipping, flicker and a visible reset.

DO NOT TOUCH OR LOOK AT ANY FILES OUTSIDE THIS WORKSPACE OR IN ANY OTHER DSH WORKSPACES. DO NOT READ OR COPY CODE FROM ANY OTHER WORKSPACES.