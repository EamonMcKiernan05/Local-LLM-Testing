# The Pot Boat at Peel Quay

Make a Peel-inspired Manx harbour corner just as a deckhand lands a wicker lobster pot on the quay. The hull settles, the rope goes slack and, for a beat, the whole weight of the pot belongs to the stone.

## The miniature

Build a real-time Three.js mini-world in isometric pixel art. Give it a bounded, solid base with finished sides, a readable silhouette and detail on the reverse. Let the miniature fill about three quarters of an uncluttered frame.

Build a short, gently kinked red-sandstone quay, a low net shed, capstans and a small timber pot boat moored alongside. Stack a few pots with clearly different sizes. Give the featured pot a solid slatted base and open sides big enough to read against the bright deck. Keep an open working patch below the quay davit.

## Daylight and materials

Use hazy golden daylight with a blue-grey basin, oxide-red shed door and lime-washed numerals painted in code. Short waves passing the harbour mouth weaken behind the quay. In the onshore-breeze preset the pennant, hull and fenders respond together, with the heaviest motion arriving last.

Shape the scene in real 3D. Pick a few light and shade colours per material and leave broad areas of colour so the small silhouettes stay legible in motion.

Build all visible water as one fixed, connected, indexed mesh. Weld neighbouring vertices, carry the surface under the banks even at the deepest trough and finish any exposed cut face on that same object. Keep its footprint and world transform fixed. Animate waves, foam and wakes on that surface, with zero visible gaps at the shore or within the water.

## The action

Lift the pot clear of the deck, slew the davit over the stone, lower it onto wooden battens and pause. Then reverse the handling operation and set it back aboard. Take up slack before lifting each time. Keep the operator at the controls and the deckhand outside the swept load. The boat should ease against its fenders over the same interval.

Drive everything from a single deterministic 60-second loop. At the seam match position, orientation, pose and velocity for the camera, people, animals and machinery. Make wind, shadows and any particles or wakes repeat at the same phase. Map the entire swept paths, including limbs and carried gear, to keep bodies clear of scenery and one another.

## Cinematic camera

Start with the pot crossing the bright gap between gunwale and quay. Circle behind the shed to reveal a lane hung with drying netting, then round the harbour side for a low view of the hull and the davit’s reflection.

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

At touchdown the pot’s feet should meet the wooden battens before the line loosens. Check the tidal stain, uninterrupted waterline, fender compression and pot shadow from the reverse angle.

## Output

Return only one self-contained HTML file that opens locally and runs offline. Embed the actual Three.js runtime, scene code, shaders, CSS and controls. Generate every mesh, texture, sky and any audio in code from a fixed seed. Use no external assets, CDNs, downloads or companion files. Resize with the window, keep UI text crisp and check two complete laps for clipping, flicker and a visible reset.

DO NOT TOUCH OR LOOK AT ANY FILES OUTSIDE THIS WORKSPACE OR IN ANY OTHER DSH WORKSPACES. DO NOT READ OR COPY CODE FROM ANY OTHER WORKSPACES.