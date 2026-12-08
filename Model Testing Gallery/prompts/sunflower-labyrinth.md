# The Sunflower Labyrinth

Build a river estate whose sunflower fields have been cut into an enormous walkable labyrinth. A timber lookout rises above the flower heads, a cornflower meadow descends to the river and a vine-covered gate opens onto the estate road.

## World and daylight

Build a full-scale, photorealistic Three.js scene in perspective. Space the named locations far enough apart for the viewer to travel through them. Give close objects backs and thickness, carry detail around bends and extend the landscape to the visible horizon in every direction the flight reveals.

Use honey-coloured afternoon sun on gently nodding flower heads. Distinguish the short packed grass paths, the uncut meadow and the tall, heavier sunflower stems. Beyond the estate, continue the valley to real distant hills.

## Water and wind

One slow river wraps around the end of the maze, visible between the flower rows at low angles and in full from the lookout. A moving cloud softens the sky reflection while the much finer wind pattern travels along the leaf canopy in a different direction.

Use exactly one stationary water object for the entire scene, a single connected, indexed Three.js mesh with shared vertices. Fix its world transform, footprint and mean level. Extend it under the banks and beyond the longest view. Where it meets land, keep terrain and water overlapping even at maximum trough. Animate waves by bounded vertical displacement and surface shading. Paint foam and wakes on that same mesh. No separate tiles or water strips. At every phase there must be zero visible gaps at the shoreline or inside the water surface.

## People, wildlife and motion

Route two walkers through different valid loops of the actual maze. A child carries a pinwheel in one hand, with clearance from leaves at its outermost reach. An estate dog traces its own closed outer path and never cuts through a hedge to rejoin a walker.

Choreograph every moving element on one fixed **96-second master loop**, driven by elapsed simulation time. At 96 seconds every actor, prop and effect must match its opening position, orientation, pose and velocity. Fit whole stride, wheel or wingbeat cycles to each applicable path. Make wind, vegetation, clouds, waves, wakes and shadows periodic too. Carry wake history across the seam. An actor that leaves the frame must physically complete its route.

## Cinematic flight

Open above the lookout, descend through the large gate into a wide empty service avenue between flowers, sweep out over the meadow and river point, then rise around the far boundary to reveal the maze pattern before returning to the lookout.

**Keep the camera FLAT, with ONLY tilting UP and DOWN, and TURNING LEFT and RIGFHT; keep camera motion SMOOTH and AVOID any SHARP TURNS or SNAPPING*

Start with **Cinematic** on. Fly the complete route on a smooth closed 3D path in one uninterrupted take. Use foreground parallax, changes of altitude and deliberate reveals. Match position, heading, speed, bank and lens across the seam. In Manual, keep the camera on its safe flight path while drag adjusts the view and wheel or pinch changes the lens. Re-enable Cinematic with a gentle return to the authored framing. **Pause** holds the master clock for inspection. **Reset View** restarts the complete take.

## What to check

At the overhead reveal the two routes should be readable in the actual layout. A wall of sunflower stems that looks solid from above must also block both walkers and the dog at ground level through every corner.

Check the camera’s near plane at its widest lens and each actor’s full swept volume between waypoints, including the last-to-first segment. Test against solid terrain, trees, rocks, walls, buildings and the other actors at the same instant. Include limbs and carried gear. Keep intended contacts stable and reroute any segment that clips. Inspect the water at grazing angles at both crest and trough. Compare equivalent frames from two full laps and step through the seam.

## Output

Return only one complete, self-contained HTML file that opens locally and runs offline. Inline the actual Three.js runtime, JavaScript, shaders, styles and controls. Generate all meshes, textures, skies and any sound procedurally from a fixed seed. Use no external assets, downloads or companion files. Fill the window, handle resize, instance repeated details and cap pixel ratio for smooth playback.
