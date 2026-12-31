# Steam Under the Chestnuts

Build a ride-on miniature railway in a public park. A green saddle-tank engine small enough for its driver to sit astride pulls two open passenger cars beneath a spreading chestnut. Adult shoes, bench height and the low platform should make the scale unmistakable.

## The miniature

Build a real-time Three.js mini-world in isometric pixel art. Give it a bounded, solid base with finished sides, a readable silhouette and detail on the reverse. Let the miniature fill about three quarters of an uncluttered frame.

Put the kidney-shaped track on one grassy parcel with a short platform, a timber ticket hut, a picnic lawn and a low tunnel through the bank. Give the tunnel a complete bore, make the carriage seats deep enough for the riders, and leave a clear view of one driving wheel through the rail-side fence.

## Daylight and materials

Use early afternoon sun through uneven leaf clusters. Paint the engine in deep bottle green with a brass dome and a warm red buffer beam. Give each exhaust puff a brief lit edge before it fades beneath the tree. Let the viewer switch the tree between summer green and copper autumn.

Shape the scene in real 3D. Pick a few light and shade colours per material and leave broad areas of colour so the small silhouettes stay legible in motion.

## The action

Start with the engine rolling out from the platform. Turn each coupled wheel through the distance travelled, keep the side rod pinned to its crank centres, and rock the riders gently over the same joints. Run one lap, brake into the platform, dwell while the guard raises and lowers a flag, then reach the opening position with the original speed.

Drive everything from a single deterministic 60-second loop. At the seam match position, orientation, pose and velocity for the camera, people, animals and machinery. Make wind, shadows and any particles or wakes repeat at the same phase. Map the entire swept paths, including limbs and carried gear, to keep bodies clear of scenery and one another.

## Cinematic camera

Open low enough on the platform side to see the driver’s feet and the moving rod. From the back of the orbit the track disappears into the bank, then the brass dome emerges through a gap between two trunks.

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

Make the front and rear of the train visibly pass both tunnel portals. Seat the passengers throughout and allow for knees, elbows, carriage overhang and the driver’s head inside the bore.

## Output

Return only one self-contained HTML file that opens locally and runs offline. Embed the actual Three.js runtime, scene code, shaders, CSS and controls. Generate every mesh, texture, sky and any audio in code from a fixed seed. Use no external assets, CDNs, downloads or companion files. Resize with the window, keep UI text crisp and check two complete laps for clipping, flicker and a visible reset.

DO NOT TOUCH OR LOOK AT ANY FILES OUTSIDE THIS WORKSPACE OR IN ANY OTHER DSH WORKSPACES. DO NOT READ OR COPY CODE FROM ANY OTHER WORKSPACES.