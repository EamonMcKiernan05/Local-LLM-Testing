# The River Hippodrome

Build an active Roman-inspired racecourse on a broad river terrace. The hippodrome has a long central spine, staggered seating cut into the bank, a portico and riverside training paddocks beyond its eastern turn.

## World and daylight

Build a full-scale, photorealistic Three.js scene in perspective. Space the named locations far enough apart for the viewer to travel through them. Give close objects backs and thickness, carry detail around bends and extend the landscape to the visible horizon in every direction the flight reveals.

Use a bright dry morning with shadows long enough to describe hooves and wheel spokes on sand. Age limestone under the stands and render lush floodplain grass outside the dusty track. Model the supporting vaults beneath the upper seating.

## Water and wind

Along the outer terrace, one continuous river surface extends under the towpath bridge. Wind pushes diagonal ripples across it. Broken reed shadows on the near edge provide a quieter counterpoint to the sharp racing shadows.

Use exactly one stationary water object for the entire scene, a single connected, indexed Three.js mesh with shared vertices. Fix its world transform, footprint and mean level. Extend it under the banks and beyond the longest view. Where it meets land, keep terrain and water overlapping even at maximum trough. Animate waves by bounded vertical displacement and surface shading. Paint foam and wakes on that same mesh. No separate tiles or water strips. At every phase there must be zero visible gaps at the shoreline or inside the water surface.

## People, wildlife and motion

Two light chariots exercise on separate fixed lanes around the spine. Each pair of horses turns on matched offset paths, drawbars stay attached, reins retain plausible slack and wheels follow different distances through curves. One attendant circles the paddock clear of the gates.

Choreograph every moving element on one fixed **96-second master loop**, driven by elapsed simulation time. At 96 seconds every actor, prop and effect must match its opening position, orientation, pose and velocity. Fit whole stride, wheel or wingbeat cycles to each applicable path. Make wind, vegetation, clouds, waves, wakes and shadows periodic too. Carry wake history across the seam. An actor that leaves the frame must physically complete its route.

## Cinematic flight

Open above the portico, descend through an empty spectator entrance, cross the course only at high clearance, sweep down the paddock outside the rail, run low along the river and climb the vaulted outer stands back to the portico.

**Keep the camera FLAT, with ONLY tilting UP and DOWN, and TURNING LEFT and RIGFHT; keep camera motion SMOOTH and AVOID any SHARP TURNS or SNAPPING*

Start with **Cinematic** on. Fly the complete route on a smooth closed 3D path in one uninterrupted take. Use foreground parallax, changes of altitude and deliberate reveals. Match position, heading, speed, bank and lens across the seam. In Manual, keep the camera on its safe flight path while drag adjusts the view and wheel or pinch changes the lens. Re-enable Cinematic with a gentle return to the authored framing. **Pause** holds the master clock for inspection. **Reset View** restarts the complete take.

## What to check

At the eastern turn the outside horse must lengthen stride without pulling through its neighbour. Check wheels, axles, harness and moving heads against the inner spine and the other team throughout both bends.

Check the camera’s near plane at its widest lens and each actor’s full swept volume between waypoints, including the last-to-first segment. Test against solid terrain, trees, rocks, walls, buildings and the other actors at the same instant. Include limbs and carried gear. Keep intended contacts stable and reroute any segment that clips. Inspect the water at grazing angles at both crest and trough. Compare equivalent frames from two full laps and step through the seam.

## Output

Return only one complete, self-contained HTML file that opens locally and runs offline. Inline the actual Three.js runtime, JavaScript, shaders, styles and controls. Generate all meshes, textures, skies and any sound procedurally from a fixed seed. Use no external assets, downloads or companion files. Fill the window, handle resize, instance repeated details and cap pixel ratio for smooth playback.