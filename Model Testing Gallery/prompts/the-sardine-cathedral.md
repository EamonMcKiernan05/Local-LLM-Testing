# The Sardine Cathedral

Create a life-size submarine landscape where a huge school of sardines circulates through a broad horseshoe reef. One side opens onto the deep blue, the other onto sunlit sand and an eelgrass meadow.

## World and daylight

Build a full-scale, photorealistic Three.js scene in perspective. Space the named locations far enough apart for the viewer to travel through them. Give close objects backs and thickness, carry detail around bends and extend the landscape to the visible horizon in every direction the flight reveals.

Use clear daylight from the real sea surface. Give each nearby fish a dark back and silver flanks, with small differences in how the scales catch the sun. Blue-green distance absorption should separate the reef towers, fish and open ocean.

## Water and wind

A single continuous ocean surface forms the sunlit ceiling above every reef chamber and meets the cay’s slopes. Use its periodic normals to drive moving light on sand and fish. The same swell bends the eelgrass more strongly near the shallows.

Use exactly one stationary water object for the entire scene, a single connected, indexed Three.js mesh with shared vertices. Fix its world transform, footprint and mean level. Extend it under the banks and beyond the longest view. Where it meets land, keep terrain and water overlapping even at maximum trough. Animate waves by bounded vertical displacement and surface shading. Paint foam and wakes on that same mesh. No separate tiles or water strips. At every phase there must be zero visible gaps at the shoreline or inside the water surface.

## People, wildlife and motion

Bend the school’s closed route around two reef pillars at different depths. Offset individual fish and pass a banking turn from the leaders to the tail of the school. Reserve inner space for a separate jackfish patrol and a clear camera corridor through the reef. Keep enough space between neighbours at maximum bank, and bring each fish back to its own starting place.

Choreograph every moving element on one fixed **96-second master loop**, driven by elapsed simulation time. At 96 seconds every actor, prop and effect must match its opening position, orientation, pose and velocity. Fit whole stride, wheel or wingbeat cycles to each applicable path. Make wind, vegetation, clouds, waves, wakes and shadows periodic too. Carry wake history across the seam. An actor that leaves the frame must physically complete its route.

## Cinematic flight

Start above the sand meadow, enter a broad horseshoe opening, fly through a naturally empty arch along the school’s outer flank, climb past a pillar into the open blue and return below the surface along the outer reef to the meadow.

**Keep the camera FLAT, with ONLY tilting UP and DOWN, and TURNING LEFT and RIGFHT; keep camera motion SMOOTH and AVOID any SHARP TURNS or SNAPPING*

Start with **Cinematic** on. Fly the complete route on a smooth closed 3D path in one uninterrupted take. Use foreground parallax, changes of altitude and deliberate reveals. Match position, heading, speed, bank and lens across the seam. In Manual, keep the camera on its safe flight path while drag adjusts the view and wheel or pinch changes the lens. Re-enable Cinematic with a gentle return to the authored framing. **Pause** holds the master clock for inspection. **Reset View** restarts the complete take.

## What to check

Make a wave of silver turn through the school as the camera reaches the opening. Its brightness must depend on fish orientation and sunlight. Check the school’s maximum width, depth and phased offsets against every reef wall.

Check the camera’s near plane at its widest lens and each actor’s full swept volume between waypoints, including the last-to-first segment. Test against solid terrain, trees, rocks, walls, buildings and the other actors at the same instant. Include limbs and carried gear. Keep intended contacts stable and reroute any segment that clips. Inspect the water at grazing angles at both crest and trough. Compare equivalent frames from two full laps and step through the seam.

## Output

Return only one complete, self-contained HTML file that opens locally and runs offline. Inline the actual Three.js runtime, JavaScript, shaders, styles and controls. Generate all meshes, textures, skies and any sound procedurally from a fixed seed. Use no external assets, downloads or companion files. Fill the window, handle resize, instance repeated details and cap pixel ratio for smooth playback.