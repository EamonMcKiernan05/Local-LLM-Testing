# The Adélie Highway

Create a full Antarctic summer coastline where a pebble rookery sits above a regular penguin route to an open sea lead. The tour must connect the bustling colony, the snowy saddle, the rocky landing and the ice cliff beyond.

## World and daylight

Build a full-scale, photorealistic Three.js scene in perspective. Space the named locations far enough apart for the viewer to travel through them. Give close objects backs and thickness, carry detail around bends and extend the landscape to the visible horizon in every direction the flight reveals.

Use broad daylight with warm low-angle sun on penguin flanks and distinctly cool snow shadows. Give the rocks wet seams near the sea and old dry guano high on the rookery. Use low, slow cloud far enough away for the colony skyline to remain legible.

## Water and wind

The sea occupies the open lead as one fixed surface meeting the rock and extending beneath the adjoining solid ice shelf. A gentle swell heaves at the landing, with fewer short ripples in the lee of the ice. Keep foam on the water material.

Use exactly one stationary water object for the entire scene, a single connected, indexed Three.js mesh with shared vertices. Fix its world transform, footprint and mean level. Extend it under the banks and beyond the longest view. Where it meets land, keep terrain and water overlapping even at maximum trough. Animate waves by bounded vertical displacement and surface shading. Paint foam and wakes on that same mesh. No separate tiles or water strips. At every phase there must be zero visible gaps at the shoreline or inside the water surface.

## People, wildlife and motion

One penguin group walks down a mapped outward lane, enters the water at the landing, swims through a clear corridor and climbs out at a different low ramp to return to its nests. Stagger the group and sample bed height so feet and swimming bodies never clip rock or ice.

Choreograph every moving element on one fixed **96-second master loop**, driven by elapsed simulation time. At 96 seconds every actor, prop and effect must match its opening position, orientation, pose and velocity. Fit whole stride, wheel or wingbeat cycles to each applicable path. Make wind, vegetation, clouds, waves, wakes and shadows periodic too. Carry wake history across the seam. An actor that leaves the frame must physically complete its route.

## Cinematic flight

Leave a nest ridge, follow the empty flank of the outward trail, clear the landing above the birds, turn along the face of the ice cliff, rise across the snowy saddle and return to the ridge from behind the colony.

**Keep the camera FLAT, with ONLY tilting UP and DOWN, and TURNING LEFT and RIGFHT; keep camera motion SMOOTH and AVOID any SHARP TURNS or SNAPPING*

Start with **Cinematic** on. Fly the complete route on a smooth closed 3D path in one uninterrupted take. Use foreground parallax, changes of altitude and deliberate reveals. Match position, heading, speed, bank and lens across the seam. In Manual, keep the camera on its safe flight path while drag adjusts the view and wheel or pinch changes the lens. Re-enable Cinematic with a gentle return to the authored framing. **Pause** holds the master clock for inspection. **Reset View** restarts the complete take.

## What to check

Give one near bird a recognisable chest marking so it can be followed back to the same nest, heading and gait phase. The wakes should begin at entry and continue on the same sea surface after it steps out.

Check the camera’s near plane at its widest lens and each actor’s full swept volume between waypoints, including the last-to-first segment. Test against solid terrain, trees, rocks, walls, buildings and the other actors at the same instant. Include limbs and carried gear. Keep intended contacts stable and reroute any segment that clips. Inspect the water at grazing angles at both crest and trough. Compare equivalent frames from two full laps and step through the seam.

## Output

Return only one complete, self-contained HTML file that opens locally and runs offline. Inline the actual Three.js runtime, JavaScript, shaders, styles and controls. Generate all meshes, textures, skies and any sound procedurally from a fixed seed. Use no external assets, downloads or companion files. Fill the window, handle resize, instance repeated details and cap pixel ratio for smooth playback.