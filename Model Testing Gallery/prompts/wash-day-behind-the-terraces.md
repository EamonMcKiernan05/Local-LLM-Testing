# Wash Day Behind the Terraces

On a breezy afternoon a checked sheet travels along a pulley line strung across a shared back green. It briefly hides the neighbour at the opposite door. Its shadow keeps crossing the brick yard after the neighbour comes back into view.

## The miniature

Build a real-time Three.js mini-world in isometric pixel art. Give it a bounded, solid base with finished sides, a readable silhouette and detail on the reverse. Let the miniature fill about three quarters of an uncluttered frame.

Make a compact tenement courtyard with two back stairs at different heights, a grass bleaching patch, worn sandstone steps and a pair of enamel wash tubs turned upside down. Thread one continuous clothesline around a wheel on each wall. Dress its near run sparsely with the checked sheet, two tea towels and clothespins.

## Daylight and materials

Use sunny weather after a passing shower. Darken damp paving directly in its stone material. A gust should reach the towels, then the large sheet and finally the ferns behind the stairs. The sheltered preset shortens the fold motion and lets the hanging weight straighten the hems.

Shape the scene in real 3D. Pick a few light and shade colours per material and leave broad areas of colour so the small silhouettes stay legible in motion.

## The action

Have one resident haul the lower return strand hand over hand. Carry the laundry partway across, pause while the sheet fills in the breeze, then draw the line back to the same mark beside the wheel. Pin both top corners, give the heavy sheet slower folds than the towels, and stop each item short of the pulleys.

Drive everything from a single deterministic 60-second loop. At the seam match position, orientation, pose and velocity for the camera, people, animals and machinery. Make wind, shadows and any particles or wakes repeat at the same phase. Map the entire swept paths, including limbs and carried gear, to keep bodies clear of scenery and one another.

## Cinematic camera

Open across the short diagonal with the sheet seen almost edge on. Round the outside stair to reveal its checks face on, then pass the opposite doorway where the resident’s silhouette reappears as the line moves back.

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

Follow the same blue square in the sheet across the yard and home. The pins must move with the rope, the damp cloth must stay clear of the stairs and its moving shadow should continue over the folded edge of a step.

## Output

Return only one self-contained HTML file that opens locally and runs offline. Embed the actual Three.js runtime, scene code, shaders, CSS and controls. Generate every mesh, texture, sky and any audio in code from a fixed seed. Use no external assets, CDNs, downloads or companion files. Resize with the window, keep UI text crisp and check two complete laps for clipping, flicker and a visible reset.

DO NOT TOUCH OR LOOK AT ANY FILES OUTSIDE THIS WORKSPACE OR IN ANY OTHER DSH WORKSPACES. DO NOT READ OR COPY CODE FROM ANY OTHER WORKSPACES.