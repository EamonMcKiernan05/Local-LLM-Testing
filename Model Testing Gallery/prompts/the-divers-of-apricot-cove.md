# The Divers of Apricot Cove

Build a full coastal swimming town around a protected cove. Stone diving towers, public sun terraces and a grassy return path connect a small beach to the ochre streets above.

## World and daylight

Build a full-scale, photorealistic Three.js scene in perspective. Space the named locations far enough apart for the viewer to travel through them. Give close objects backs and thickness, carry detail around bends and extend the landscape to the visible horizon in every direction the flight reveals.

Use bright morning sun. Model water-darkened stone, faded striped changing sheds and small towels attached to rails. Keep open room over the dive basin and give the rocky sides enough visible underwater depth to explain why the towers stand here.

## Water and wind

Sea and dive basin share one fixed connected surface, with subdued swell through the cove mouth. A diver’s entry drives ripples and aerated colour on the same material. Show the towers’ reflections meeting the submerged masonry right up to the seaward steps.

Use exactly one stationary water object for the entire scene, a single connected, indexed Three.js mesh with shared vertices. Fix its world transform, footprint and mean level. Extend it under the banks and beyond the longest view. Where it meets land, keep terrain and water overlapping even at maximum trough. Animate waves by bounded vertical displacement and surface shading. Paint foam and wakes on that same mesh. No separate tiles or water strips. At every phase there must be zero visible gaps at the shoreline or inside the water surface.

## People, wildlife and motion

Two exhibition divers have separate towers, landing volumes, underwater return lanes, ladders and stair loops. Each climbs, dives, enters the water, swims to a real ladder and returns to the starting pose. Stagger the dives and allow room for arms at full extension in each landing and swimming lane.

Choreograph every moving element on one fixed **96-second master loop**, driven by elapsed simulation time. At 96 seconds every actor, prop and effect must match its opening position, orientation, pose and velocity. Fit whole stride, wheel or wingbeat cycles to each applicable path. Make wind, vegetation, clouds, waves, wakes and shadows periodic too. Carry wake history across the seam. An actor that leaves the frame must physically complete its route.

## Cinematic flight

Open in the upper street, traverse the wide public arch to the terrace, descend outside the diving volumes to the cove mouth, fly parallel to the beach and climb back along the grassy access path.

**Keep the camera FLAT, with ONLY tilting UP and DOWN, and TURNING LEFT and RIGFHT; keep camera motion SMOOTH and AVOID any SHARP TURNS or SNAPPING*

Start with **Cinematic** on. Fly the complete route on a smooth closed 3D path in one uninterrupted take. Use foreground parallax, changes of altitude and deliberate reveals. Match position, heading, speed, bank and lens across the seam. In Manual, keep the camera on its safe flight path while drag adjusts the view and wheel or pinch changes the lens. Re-enable Cinematic with a gentle return to the authored framing. **Pause** holds the master clock for inspection. **Reset View** restarts the complete take.

## What to check

Time the beach pass so one diver surfaces and reaches a ladder while the other is clearly visible waiting above. Confirm foot planting on the platform and stairs, hand placement on ladder rails and no visible relocation after entry.

Check the camera’s near plane at its widest lens and each actor’s full swept volume between waypoints, including the last-to-first segment. Test against solid terrain, trees, rocks, walls, buildings and the other actors at the same instant. Include limbs and carried gear. Keep intended contacts stable and reroute any segment that clips. Inspect the water at grazing angles at both crest and trough. Compare equivalent frames from two full laps and step through the seam.

## Output

Return only one complete, self-contained HTML file that opens locally and runs offline. Inline the actual Three.js runtime, JavaScript, shaders, styles and controls. Generate all meshes, textures, skies and any sound procedurally from a fixed seed. Use no external assets, downloads or companion files. Fill the window, handle resize, instance repeated details and cap pixel ratio for smooth playback.