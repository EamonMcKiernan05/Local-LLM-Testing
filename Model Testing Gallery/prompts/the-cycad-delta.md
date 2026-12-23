# The Cycad Delta

Build a Cretaceous river plain wide enough for a family of long-necked dinosaurs to circulate around a stand of mature cycads. The flight passes through fern woodland, opens onto the river and returns high above a sandstone escarpment.

## World and daylight

Build a full-scale, photorealistic Three.js scene in perspective. Space the named locations far enough apart for the viewer to travel through them. Give close objects backs and thickness, carry detail around bends and extend the landscape to the visible horizon in every direction the flight reveals.

Use golden morning light filtered through araucaria branches, with cloud shadows travelling across the humid valley floor. Populate the scene with horsetails, cycads and layered ferns appropriate to the setting. Vary leaf stiffness between exposed ground and the shaded grove.

## Water and wind

One great river divides around a low sediment island and reunites at a broad bend. Keep the same surface continuous over both channels, with calmer ripples in the sheltered arm and scattered rolling highlights in the main current.

Use exactly one stationary water object for the entire scene, a single connected, indexed Three.js mesh with shared vertices. Fix its world transform, footprint and mean level. Extend it under the banks and beyond the longest view. Where it meets land, keep terrain and water overlapping even at maximum trough. Animate waves by bounded vertical displacement and surface shading. Paint foam and wakes on that same mesh. No separate tiles or water strips. At every phase there must be zero visible gaps at the shoreline or inside the water surface.

## People, wildlife and motion

Three sauropods walk closed outer-grove routes with deliberate limb timing and independent head sweeps. The footprints are dry and firm. Let compressed fern tips rise after the tail passes. Smaller pterosaurs take a separate aerial circuit well above tails and canopy.

Choreograph every moving element on one fixed **96-second master loop**, driven by elapsed simulation time. At 96 seconds every actor, prop and effect must match its opening position, orientation, pose and velocity. Fit whole stride, wheel or wingbeat cycles to each applicable path. Make wind, vegetation, clouds, waves, wakes and shadows periodic too. Carry wake history across the seam. An actor that leaves the frame must physically complete its route.

## Cinematic flight

Start above the escarpment shoulder, descend an open aisle in the fern woodland, cross the sediment island, follow the downstream bend and climb the back of the escarpment through a wide pass to the shoulder.

**Keep the camera FLAT, with ONLY tilting UP and DOWN, and TURNING LEFT and RIGFHT; keep camera motion SMOOTH and AVOID any SHARP TURNS or SNAPPING*

Start with **Cinematic** on. Fly the complete route on a smooth closed 3D path in one uninterrupted take. Use foreground parallax, changes of altitude and deliberate reveals. Match position, heading, speed, bank and lens across the seam. In Manual, keep the camera on its safe flight path while drag adjusts the view and wheel or pinch changes the lens. Re-enable Cinematic with a gentle return to the authored framing. **Pause** holds the master clock for inspection. **Reset View** restarts the complete take.

## What to check

At the river opening the herd should appear at its full scale against shoulder-high ferns. Verify the entire swept neck and tail, including their outer reach on the tightest turn, against trunks, other animals and the camera.

Check the camera’s near plane at its widest lens and each actor’s full swept volume between waypoints, including the last-to-first segment. Test against solid terrain, trees, rocks, walls, buildings and the other actors at the same instant. Include limbs and carried gear. Keep intended contacts stable and reroute any segment that clips. Inspect the water at grazing angles at both crest and trough. Compare equivalent frames from two full laps and step through the seam.

## Output

Return only one complete, self-contained HTML file that opens locally and runs offline. Inline the actual Three.js runtime, JavaScript, shaders, styles and controls. Generate all meshes, textures, skies and any sound procedurally from a fixed seed. Use no external assets, downloads or companion files. Fill the window, handle resize, instance repeated details and cap pixel ratio for smooth playback.