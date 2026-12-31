# The Barrel Organ at Chestnut Square

Give a Saturday market square a single sound-producing object you can understand by looking at it. A busker turns a green barrel organ and small wooden figures bow in the open front while a terrier waits under the cart.

## The miniature

Build a real-time Three.js mini-world in isometric pixel art. Give it a bounded, solid base with finished sides, a readable silhouette and detail on the reverse. Let the miniature fill about three quarters of an uncluttered frame.

Make a triangular patch of setts with a bakery window at one edge, an iron bench under a chestnut and room to walk around the organ cart. Open one side panel so the grooved crank handle, pinned barrel, levers and folded bellows are visible. Limit the decoration to worn gold trim and three painted wooden figures.

## Daylight and materials

Choose midmorning light broken by the chestnut canopy. A passing band of shade crosses the pale cobbles and green cart. In the clearer-sky preset a bright edge should briefly travel over the curved brass pipe mouths as the camera passes. Keep the shaded levers easy to read.

Shape the scene in real 3D. Pick a few light and shade colours per material and leave broad areas of colour so the small silhouettes stay legible in motion.

## The action

Keep the busker’s palm on a freely turning handle grip as the crank completes whole revolutions. Couple bellows travel to its eccentric and the figures’ levers to distinct pin groups on the barrel. The terrier rises, walks a small circuit clear of the wheels and settles on the same patch. If the viewer enables sound, synthesize the notes from the actual pin events.

Drive everything from a single deterministic 60-second loop. At the seam match position, orientation, pose and velocity for the camera, people, animals and machinery. Make wind, shadows and any particles or wakes repeat at the same phase. Map the entire swept paths, including limbs and carried gear, to keep bodies clear of scenery and one another.

## Cinematic camera

Begin on the audience side with one figure already starting its bow. Circle to the open side as the figure rises so the viewer can trace the action back to the barrel, then return past the terrier’s patch of sun.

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

Choose one conspicuous brass pin and give its wooden figure a red hat. The lever must move when that pin arrives, and the hat’s shadow must tip at the same point on the next revolution.

## Output

Return only one self-contained HTML file that opens locally and runs offline. Embed the actual Three.js runtime, scene code, shaders, CSS and controls. Generate every mesh, texture, sky and any audio in code from a fixed seed. Use no external assets, CDNs, downloads or companion files. Resize with the window, keep UI text crisp and check two complete laps for clipping, flicker and a visible reset.

DO NOT TOUCH OR LOOK AT ANY FILES OUTSIDE THIS WORKSPACE OR IN ANY OTHER DSH WORKSPACES. DO NOT READ OR COPY CODE FROM ANY OTHER WORKSPACES.