# The Peloton at Lake Aveline

Build a mountain-lake road circuit with a little ferry village, an uphill hairpin, a larch col and a cliff gallery carrying the road back to the village. The riders should travel through a landscape big enough for the camera to take a different route.

## World and daylight

Build a full-scale, photorealistic Three.js scene in perspective. Space the named locations far enough apart for the viewer to travel through them. Give close objects backs and thickness, carry detail around bends and extend the landscape to the visible horizon in every direction the flight reveals.

Use mountain daylight after high cloud clears. Give the meadow short grazing patches and long grass along the road edge. The gallery has repeated masonry openings, a closed stone roof and realistic inner clearance around the curve.

## Water and wind

One lake fills the valley to a distant wooded headland. The offshore surface catches sun glitter while the water in the gallery’s shadow retains blue-green colour. Wind catspaws cross the lake ahead of ripples in the grass at the ferry ramp.

Use exactly one stationary water object for the entire scene, a single connected, indexed Three.js mesh with shared vertices. Fix its world transform, footprint and mean level. Extend it under the banks and beyond the longest view. Where it meets land, keep terrain and water overlapping even at maximum trough. Animate waves by bounded vertical displacement and surface shading. Paint foam and wakes on that same mesh. No separate tiles or water strips. At every phase there must be zero visible gaps at the shoreline or inside the water surface.

## People, wildlife and motion

A small peloton rides a closed road circuit, slows appropriately at the hairpin and keeps staggered wheel spacing. Bank each bicycle and rider about real tyre contacts. A ferry attendant walks a separate landing loop behind the roadside barrier.

Choreograph every moving element on one fixed **96-second master loop**, driven by elapsed simulation time. At 96 seconds every actor, prop and effect must match its opening position, orientation, pose and velocity. Fit whole stride, wheel or wingbeat cycles to each applicable path. Make wind, vegetation, clouds, waves, wakes and shadows periodic too. Carry wake history across the seam. An actor that leaves the frame must physically complete its route.

## Cinematic flight

Leave the ferry village, fly just offshore parallel to the cliff gallery’s openings, climb outside the hairpin, cross the col over the meadow and descend through a different opening in the village roofline to the landing.

**Keep the camera FLAT, with ONLY tilting UP and DOWN, and TURNING LEFT and RIGFHT; keep camera motion SMOOTH and AVOID any SHARP TURNS or SNAPPING*

Start with **Cinematic** on. Fly the complete route on a smooth closed 3D path in one uninterrupted take. Use foreground parallax, changes of altitude and deliberate reveals. Match position, heading, speed, bank and lens across the seam. In Manual, keep the camera on its safe flight path while drag adjusts the view and wheel or pinch changes the lens. Re-enable Cinematic with a gentle return to the authored framing. **Pause** holds the master clock for inspection. **Reset View** restarts the complete take.

## What to check

Set the cycling pace so the group becomes visible through successive gallery openings during the low pass. No handlebar, outside pedal or trailing wheel may graze the parapet or another rider where the road curves most tightly.

Check the camera’s near plane at its widest lens and each actor’s full swept volume between waypoints, including the last-to-first segment. Test against solid terrain, trees, rocks, walls, buildings and the other actors at the same instant. Include limbs and carried gear. Keep intended contacts stable and reroute any segment that clips. Inspect the water at grazing angles at both crest and trough. Compare equivalent frames from two full laps and step through the seam.

## Output

Return only one complete, self-contained HTML file that opens locally and runs offline. Inline the actual Three.js runtime, JavaScript, shaders, styles and controls. Generate all meshes, textures, skies and any sound procedurally from a fixed seed. Use no external assets, downloads or companion files. Fill the window, handle resize, instance repeated details and cap pixel ratio for smooth playback.