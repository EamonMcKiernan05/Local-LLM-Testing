# Bell Practice at the Roofless Priory

Give a small roofless priory one working bell in a freestanding oak frame. A caretaker takes the rope, sounds the bell twice and listens as two jackdaws return to their ledge. The ruin should look like a place someone still unlocks in the morning.

## The miniature

Build a real-time Three.js mini-world in isometric pixel art. Give it a bounded, solid base with finished sides, a readable silhouette and detail on the reverse. Let the miniature fill about three quarters of an uncluttered frame.

Keep the nave knee-high at one end and preserve a single pointed window and half a gable at the other. Build masonry as bonded courses with uneven coping and exposed rubble at broken ends. Reuse a few fallen stones as seats beside a mown path. Place the bell frame on intact paving where the camera can see straight through it.

## Daylight and materials

Use low golden sun and cool shadows inside the window reveals. Pick out sun-bleached mortar, rusty iron straps and grass in joints deep enough to retain soil. A thin-frost preset can pale the grass and the tops of stones while leaving sheltered undersides dark.

Shape the scene in real 3D. Pick a few light and shade colours per material and leave broad areas of colour so the small silhouettes stay legible in motion.

## The action

Link the caretaker’s two pulls to the headstock and clapper with a slight delay before each strike. Let the second swing die away. Keep the rope on its wheel and hands with the rope. Give the jackdaws staggered circuits outside the bell frame and bring each back, wings folded, to its own unmoved stone.

Drive everything from a single deterministic 60-second loop. At the seam match position, orientation, pose and velocity for the camera, people, animals and machinery. Make wind, shadows and any particles or wakes repeat at the same phase. Map the entire swept paths, including limbs and carried gear, to keep bodies clear of scenery and one another.

## Cinematic camera

Open through the broken window with the bell visible in the gap. Circle the gable until its thickness and the oak frame separate, then return along the open side of the nave where the birds’ silhouettes cross the grass.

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

Show daylight between the clapper and the lip immediately before the strike. From the back, the broken wall must reveal rubble depth and the birds must clear its tallest stones on approach.

## Output

Return only one self-contained HTML file that opens locally and runs offline. Embed the actual Three.js runtime, scene code, shaders, CSS and controls. Generate every mesh, texture, sky and any audio in code from a fixed seed. Use no external assets, CDNs, downloads or companion files. Resize with the window, keep UI text crisp and check two complete laps for clipping, flicker and a visible reset.
© 2026 Eamon McKiernan — model testing gallery
Sou