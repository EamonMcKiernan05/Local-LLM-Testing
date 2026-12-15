# The Ropemaker’s Mile

Build a life-size Baltic ropewalk district beside a long harbour. From the gable of the covered ropewalk the viewer can look past oak sailing berths and brick sail lofts to a grassy breakwater lined with retired capstans.

## World and daylight

Build a full-scale, photorealistic Three.js scene in perspective. Space the named locations far enough apart for the viewer to travel through them. Give close objects backs and thickness, carry detail around bends and extend the landscape to the visible horizon in every direction the flight reveals.

Use low morning sun across the ropewalk’s open sides. Alternating timber posts cast bars of shade over hemp fibres and a pale brick path. Give the far shore a working skyline and keep the long shed wide enough for two separate pedestrian aisles and a clear camera aisle.

## Water and wind

The harbour narrows between two projecting quays. Drive wind ripples across the mouth and damp them behind the breakwater. Let old rope fenders swing slightly over their reflected counterparts. A strip of couch grass bending progressively along the breakwater announces the next gust.

Use exactly one stationary water object for the entire scene, a single connected, indexed Three.js mesh with shared vertices. Fix its world transform, footprint and mean level. Extend it under the banks and beyond the longest view. Where it meets land, keep terrain and water overlapping even at maximum trough. Animate waves by bounded vertical displacement and surface shading. Paint foam and wakes on that same mesh. No separate tiles or water strips. At every phase there must be zero visible gaps at the shoreline or inside the water surface.

## People, wildlife and motion

Two ropemakers walk a circuit in separate aisles joined by turning bays. A harbour tender follows a rounded circuit outside the berths. Let its wake reach the fenders on the return leg. Keep ropes, people, camera and tender in distinct corridors even where their paths overlap in projection.

Choreograph every moving element on one fixed **96-second master loop**, driven by elapsed simulation time. At 96 seconds every actor, prop and effect must match its opening position, orientation, pose and velocity. Fit whole stride, wheel or wingbeat cycles to each applicable path. Make wind, vegetation, clouds, waves, wakes and shadows periodic too. Carry wake history across the seam. An actor that leaves the frame must physically complete its route.

## Cinematic flight

Start at the ropewalk gable, fly down its open central aisle, exit into the capstan court, curve over the breakwater, then climb above the sail lofts and descend along the street outside the shed to the original gable bearing.

**Keep the camera FLAT, with ONLY tilting UP and DOWN, and TURNING LEFT and RIGFHT; keep camera motion SMOOTH and AVOID any SHARP TURNS or SNAPPING*

Start with **Cinematic** on. Fly the complete route on a smooth closed 3D path in one uninterrupted take. Use foreground parallax, changes of altitude and deliberate reveals. Match position, heading, speed, bank and lens across the seam. In Manual, keep the camera on its safe flight path while drag adjusts the view and wheel or pinch changes the lens. Re-enable Cinematic with a gentle return to the authored framing. **Pause** holds the master clock for inspection. **Reset View** restarts the complete take.

## What to check

At the quiet end of the basin, the reflected alternating posts should break into strips when the tender’s wake arrives, then resolve again. At the same bearing one circuit later the same worker should emerge from the same patch of sun.

Check the camera’s near plane at its widest lens and each actor’s full swept volume between waypoints, including the last-to-first segment. Test against solid terrain, trees, rocks, walls, buildings and the other actors at the same instant. Include limbs and carried gear. Keep intended contacts stable and reroute any segment that clips. Inspect the water at grazing angles at both crest and trough. Compare equivalent frames from two full laps and step through the seam.

## Output

Return only one complete, self-contained HTML file that opens locally and runs offline. Inline the actual Three.js runtime, JavaScript, shaders, styles and controls. Generate all meshes, textures, skies and any sound procedurally from a fixed seed. Use no external assets, downloads or companion files. Fill the window, handle resize, instance repeated details and cap pixel ratio for smooth playback.