# The Wind-Farm Service Run

Build a full offshore wind-farm landscape linking a dune coast, maintenance harbour and two staggered rows of turbines. The open sea should feel much larger than the industrial structures, even when the route passes close to their foundations.

## World and daylight

Build a full-scale, photorealistic Three.js scene in perspective. Space the named locations far enough apart for the viewer to travel through them. Give close objects backs and thickness, carry detail around bends and extend the landscape to the visible horizon in every direction the flight reveals.

Use clear North Sea afternoon light under passing fields of cumulus. Give blades recognisable aerofoil sections, painted tower seams and a grounded scale through the harbour shed, grassed sea wall and ladders on the transition pieces.

## Water and wind

One fixed ocean object extends from the harbour basin through the breakwater gap to the horizon. Animate longer, directional swell offshore and weaker chop in the harbour. Compression against the foundations makes moving foam patterns on this surface.

Use exactly one stationary water object for the entire scene, a single connected, indexed Three.js mesh with shared vertices. Fix its world transform, footprint and mean level. Extend it under the banks and beyond the longest view. Where it meets land, keep terrain and water overlapping even at maximum trough. Animate waves by bounded vertical displacement and surface shading. Paint foam and wakes on that same mesh. No separate tiles or water strips. At every phase there must be zero visible gaps at the shoreline or inside the water surface.

## People, wildlife and motion

A service vessel follows a navigable loop between two foundations and returns by the buoyed harbour channel. Two workers walk separate quay circuits. Use complete integer rotations of the turbine rotors per master lap, with blade tips and the vessel mast outside the flight envelope.

Choreograph every moving element on one fixed **96-second master loop**, driven by elapsed simulation time. At 96 seconds every actor, prop and effect must match its opening position, orientation, pose and velocity. Fit whole stride, wheel or wingbeat cycles to each applicable path. Make wind, vegetation, clouds, waves, wakes and shadows periodic too. Carry wake history across the seam. An actor that leaves the frame must physically complete its route.

## Cinematic flight

Begin at the harbour shed, follow the inner sea wall, run low through the open breakwater mouth, climb a clear corridor between the turbine rows and return along the dune coast to the service yard. Stay outside all rotor discs even under maximum blade flex.

**Keep the camera FLAT, with ONLY tilting UP and DOWN, and TURNING LEFT and RIGFHT; keep camera motion SMOOTH and AVOID any SHARP TURNS or SNAPPING*

Start with **Cinematic** on. Fly the complete route on a smooth closed 3D path in one uninterrupted take. Use foreground parallax, changes of altitude and deliberate reveals. Match position, heading, speed, bank and lens across the seam. In Manual, keep the camera on its safe flight path while drag adjusts the view and wheel or pinch changes the lens. Re-enable Cinematic with a gentle return to the authored framing. **Pause** holds the master clock for inspection. **Reset View** restarts the complete take.

## What to check

On the row pass, rotor shadows should sweep across waves before each tower falls behind the camera. At the harbour mouth the offshore and sheltered patterns must blend across one surface, with no join revealed on approach.

Check the camera’s near plane at its widest lens and each actor’s full swept volume between waypoints, including the last-to-first segment. Test against solid terrain, trees, rocks, walls, buildings and the other actors at the same instant. Include limbs and carried gear. Keep intended contacts stable and reroute any segment that clips. Inspect the water at grazing angles at both crest and trough. Compare equivalent frames from two full laps and step through the seam.

## Output

Return only one complete, self-contained HTML file that opens locally and runs offline. Inline the actual Three.js runtime, JavaScript, shaders, styles and controls. Generate all meshes, textures, skies and any sound procedurally from a fixed seed. Use no external assets, downloads or companion files. Fill the window, handle resize, instance repeated details and cap pixel ratio for smooth playback.