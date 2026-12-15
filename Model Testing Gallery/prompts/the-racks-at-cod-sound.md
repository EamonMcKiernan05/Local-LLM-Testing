# The Racks at Cod Sound

Build an entire northern fishing settlement around a fjord inlet, its tall fish-drying racks making a second wooden skyline above red boathouses. The fjord continues far past the settlement between snow-streaked mountains.

## World and daylight

Build a full-scale, photorealistic Three.js scene in perspective. Space the named locations far enough apart for the viewer to travel through them. Give close objects backs and thickness, carry detail around bends and extend the landscape to the visible horizon in every direction the flight reveals.

Use low summer sunlight grazing the racks. Construct cross-bracing, knotted pairs of drying fish, grass roofs, rough stone landings and a clear gravel street between the rack rows. Keep the landing steps and far ridge readable in the cooler sky fill.

## Water and wind

Long, modest swells enter the fjord before short wind ripples appear on their backs. Match the bright ripple bands to wind passing through foreground grass. At the quay, soften the swell and interrupt the sky reflection with the boathouses and their timber piles.

Use exactly one stationary water object for the entire scene, a single connected, indexed Three.js mesh with shared vertices. Fix its world transform, footprint and mean level. Extend it under the banks and beyond the longest view. Where it meets land, keep terrain and water overlapping even at maximum trough. Animate waves by bounded vertical displacement and surface shading. Paint foam and wakes on that same mesh. No separate tiles or water strips. At every phase there must be zero visible gaps at the shoreline or inside the water surface.

## People, wildlife and motion

A worker circles the base of the racks with a basket, a second one checks knots from a fixed platform and a pair of gulls glides a broad closed course outside the racks. Move hanging fish as restrained pendulums with tie points fixed and enough spacing to avoid intersections.

Choreograph every moving element on one fixed **96-second master loop**, driven by elapsed simulation time. At 96 seconds every actor, prop and effect must match its opening position, orientation, pose and velocity. Fit whole stride, wheel or wingbeat cycles to each applicable path. Make wind, vegetation, clouds, waves, wakes and shadows periodic too. Carry wake history across the seam. An actor that leaves the frame must physically complete its route.

## Cinematic flight

Start beside a red gable, fly the full clear rack street, peel out over the landing, skim parallel to the fjord wall, rise above the grass roofs, then return around the far rack row to the original red gable.

**Keep the camera FLAT, with ONLY tilting UP and DOWN, and TURNING LEFT and RIGFHT; keep camera motion SMOOTH and AVOID any SHARP TURNS or SNAPPING*

Start with **Cinematic** on. Fly the complete route on a smooth closed 3D path in one uninterrupted take. Use foreground parallax, changes of altitude and deliberate reveals. Match position, heading, speed, bank and lens across the seam. In Manual, keep the camera on its safe flight path while drag adjusts the view and wheel or pinch changes the lens. Re-enable Cinematic with a gentle return to the authored framing. **Pause** holds the master clock for inspection. **Reset View** restarts the complete take.

## What to check

The hanging pairs should sway noticeably more in the exposed end row than in the row sheltered behind a boathouse. As the flight turns, the scene’s wind direction must still agree across the racks, grass and fjord.

Check the camera’s near plane at its widest lens and each actor’s full swept volume between waypoints, including the last-to-first segment. Test against solid terrain, trees, rocks, walls, buildings and the other actors at the same instant. Include limbs and carried gear. Keep intended contacts stable and reroute any segment that clips. Inspect the water at grazing angles at both crest and trough. Compare equivalent frames from two full laps and step through the seam.

## Output

Return only one complete, self-contained HTML file that opens locally and runs offline. Inline the actual Three.js runtime, JavaScript, shaders, styles and controls. Generate all meshes, textures, skies and any sound procedurally from a fixed seed. Use no external assets, downloads or companion files. Fill the window, handle resize, instance repeated details and cap pixel ratio for smooth playback.