# The Sunday Tennis Rally

Build one clay tennis court tucked into an old public park. Two club players keep a single yellow ball travelling between them. The viewer should be able to follow a complete rally from either the pavilion or the hedge side.

## The miniature

Build a real-time Three.js mini-world in isometric pixel art. Give it a bounded, solid base with finished sides, a readable silhouette and detail on the reverse. Let the miniature fill about three quarters of an uncluttered frame.

Fit a brick pavilion with a clock, a chalk line cart, an umpire’s chair and a windbreak on the far fence. Give the near sideline enough open margin for both players to move. Make the court a dusty brick red and preserve clean broken-white lines at the scene’s low rendering resolution.

## Daylight and materials

Keep the sun warm and low across the court so the ball and its shadow converge at each bounce. A light crosswind moves the loose top of the windbreak and the nearby birch leaves. A bright overcast preset should preserve the yellow ball against both the dark hedge and the court.

Shape the scene in real 3D. Pick a few light and shade colours per material and leave broad areas of colour so the small silhouettes stay legible in motion.

## The action

Open mid-rally. Script four alternating groundstrokes, each with a plausible arc, a smaller outgoing vertical speed at its single court bounce and a clean racket contact. Lead the players into split steps, turn their shoulders, then recover to ready position. Repeat the six-second rally ten times per master loop. Give the ball a persistent mark so spin is visible up close.

Drive everything from a single deterministic 60-second loop. At the seam match position, orientation, pose and velocity for the camera, people, animals and machinery. Make wind, shadows and any particles or wakes repeat at the same phase. Map the entire swept paths, including limbs and carried gear, to keep bodies clear of scenery and one another.

## Cinematic camera

Open diagonally over the near baseline. Allow the net posts to slide across the pavilion as the camera reaches a side-on view, then show the recovering player through the gap between the umpire’s chair and the hedge.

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

Keep one ball throughout. Click Pause at the bounce to see its shadow meet it, and again at a net crossing to see a genuine strip of air below it. Include racket, arm and fence clearance at full reach.

## Output

Return only one self-contained HTML file that opens locally and runs offline. Embed the actual Three.js runtime, scene code, shaders, CSS and controls. Generate every mesh, texture, sky and any audio in code from a fixed seed. Use no external assets, CDNs, downloads or companion files. Resize with the window, keep UI text crisp and check two complete laps for clipping, flicker and a visible reset.

DO NOT TOUCH OR LOOK AT ANY FILES OUTSIDE THIS WORKSPACE OR IN ANY OTHER DSH WORKSPACES. DO NOT READ OR COPY CODE FROM ANY OTHER WORKSPACES.