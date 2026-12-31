# Tea at the Canoe Bivouac

An enamel mug catches the last direct sunlight outside a small canvas tent. Below it, a single cedar canoe lifts on a passing swell and its mooring line gently comes taut. Make this feel like a quiet evening two people could really spend on this shore.

## The miniature

Build a real-time Three.js mini-world in isometric pixel art. Give it a bounded, solid base with finished sides, a readable silhouette and detail on the reverse. Let the miniature fill about three quarters of an uncluttered frame.

Build a sloping patch of pine duff ending in a short gravel beach. Use an A-frame tent with an open flap and a glimpse of a rolled blanket, two folding stools, a camp stove and a metal kettle. Pull one paddle up onto the bank. Set the canoe afloat just seaward of the beach and tie its bow to a low timber post.

## Daylight and materials

Use honey-coloured late afternoon light through the canvas and a cool reflected sky in the enamel. Give the lake a broad, slow swell with fine ripples in exposed water. Offer a breezier preset in which the tent hem lifts, pine tips move and the mooring line tightens earlier in the same swell.

Shape the scene in real 3D. Pick a few light and shade colours per material and leave broad areas of colour so the small silhouettes stay legible in motion.

Build all visible water as one fixed, connected, indexed mesh. Weld neighbouring vertices, carry the surface under the banks even at the deepest trough and finish any exposed cut face on that same object. Keep its footprint and world transform fixed. Animate waves, foam and wakes on that surface, with zero visible gaps at the shore or within the water.

## The action

One camper warms their hands on the mug, takes a sip and returns it to a visible ring on the folding table. The other closes a book around one finger and opens it to the same page. Keep hands on the actual handles and covers. Let the canoe heave with the local wave and yaw within the available length of rope.

Drive everything from a single deterministic 60-second loop. At the seam match position, orientation, pose and velocity for the camera, people, animals and machinery. Make wind, shadows and any particles or wakes repeat at the same phase. Map the entire swept paths, including limbs and carried gear, to keep bodies clear of scenery and one another.

## Cinematic camera

Begin at a shallow angle from the water side, with the tent framed between the bow and the post. As the orbit reaches the back of camp, carry the camera high enough to see the mug return to the table and the canoe’s shadow through the shallows.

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

At the crest the canoe should rise with its hull still touching the lake. At the trough show water between keel and gravel. The mooring line should sag and the tent’s thin guy lines must remain attached through the whole orbit.

## Output

Return only one self-contained HTML file that opens locally and runs offline. Embed the actual Three.js runtime, scene code, shaders, CSS and controls. Generate every mesh, texture, sky and any audio in code from a fixed seed. Use no external assets, CDNs, downloads or companion files. Resize with the window, keep UI text crisp and check two complete laps for clipping, flicker and a visible reset.

DO NOT TOUCH OR LOOK AT ANY FILES OUTSIDE THIS WORKSPACE OR IN ANY OTHER DSH WORKSPACES. DO NOT READ OR COPY CODE FROM ANY OTHER WORKSPACES.