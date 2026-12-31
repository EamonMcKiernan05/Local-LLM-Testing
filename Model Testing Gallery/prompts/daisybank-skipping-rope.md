# Skipping Rope at Daisybank School

Three children have claimed a chalk square in a small schoolyard. Two turn a long red skipping rope while the third hops to its beat. The moving arc and its shadow should make the rhythm clear even with the sound off.

## The miniature

Build a real-time Three.js mini-world in isometric pixel art. Give it a bounded, solid base with finished sides, a readable silhouette and detail on the reverse. Let the miniature fill about three quarters of an uncluttered frame.

Build a slate-roofed school entry, a plane tree, a low brick wall and a side alley with a bicycle rack. Put the game on a pale patch of tarmac so the rope stays visible against both ground and sky. Keep chalk hopscotch marks and a discarded satchel well outside its sweep.

## Daylight and materials

Use sunny early-autumn daylight with soft leaf shadows outside the chalk square. Keep the rope a saturated brick red and the children’s jumpers distinct from the school colours behind them. An overcast preset replaces the hard shadow cue with a brighter patch of ground under the rope.

Shape the scene in real 3D. Pick a few light and shade colours per material and leave broad areas of colour so the small silhouettes stay legible in motion.

## The action

Anchor the rope ends to the turning hands at all times. Give the middle enough sag to brush a narrow strip of tarmac each turn. Time the jumper’s push-off so both shoes clear the rope, follow with bent knees at landing and pause for one breath between runs of jumps. Return the rope, feet and hands to the starting phase.

Drive everything from a single deterministic 60-second loop. At the seam match position, orientation, pose and velocity for the camera, people, animals and machinery. Make wind, shadows and any particles or wakes repeat at the same phase. Map the entire swept paths, including limbs and carried gear, to keep bodies clear of scenery and one another.

## Cinematic camera

Open at a three-quarter angle where there is daylight between the jumper’s shoes and the moving rope. Circle past the bike rack to show the line between both turning hands, then along the front wall where the rope’s shadow describes its full arc.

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

Pause as the rope sweeps under the jumper. Both shoes should be above it, the middle should just graze the marked strip and each end should still be in its owner’s hand. Resume into the same beat.

## Output

Return only one self-contained HTML file that opens locally and runs offline. Embed the actual Three.js runtime, scene code, shaders, CSS and controls. Generate every mesh, texture, sky and any audio in code from a fixed seed. Use no external assets, CDNs, downloads or companion files. Resize with the window, keep UI text crisp and check two complete laps for clipping, flicker and a visible reset.

DO NOT TOUCH OR LOOK AT ANY FILES OUTSIDE THIS WORKSPACE OR IN ANY OTHER DSH WORKSPACES. DO NOT READ OR COPY CODE FROM ANY OTHER WORKSPACES.