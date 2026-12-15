# Wind Wheels at the Soda Flats

Build an immense salt flat where three land yachts run a marked circuit beside a single blue brine lagoon. Beyond the race are a canvas timing pavilion, grassed gypsum knolls and a low desert pass.

## World and daylight

Build a full-scale, photorealistic Three.js scene in perspective. Space the named locations far enough apart for the viewer to travel through them. Give close objects backs and thickness, carry detail around bends and extend the landscape to the visible horizon in every direction the flight reveals.

Use pale clear sunshine with a warm late-afternoon edge. Render cracked salt as fine relief graded from bright dry crust to dark damp margin. Keep the wet racing lane matte enough to distinguish it from actual lagoon water.

## Water and wind

The lagoon is a long connected flooded trench with tapered shallow shelves. Introduce a repeating ripple front across its open middle. Carry that wind pulse over the raised bank to the grass plumes and into the sails with local shelter from the timing pavilion.

Use exactly one stationary water object for the entire scene, a single connected, indexed Three.js mesh with shared vertices. Fix its world transform, footprint and mean level. Extend it under the banks and beyond the longest view. Where it meets land, keep terrain and water overlapping even at maximum trough. Animate waves by bounded vertical displacement and surface shading. Paint foam and wakes on that same mesh. No separate tiles or water strips. At every phase there must be zero visible gaps at the shoreline or inside the water surface.

## People, wildlife and motion

Give the yachts continuous wind-relative motion, stable three-wheel contacts and controlled turns on a closed course with two wide reaches. Stagger starts, wheel paths and turns to leave room for booms at maximum extension. One timekeeper on a platform repeats a flag signal.

Choreograph every moving element on one fixed **96-second master loop**, driven by elapsed simulation time. At 96 seconds every actor, prop and effect must match its opening position, orientation, pose and velocity. Fit whole stride, wheel or wingbeat cycles to each applicable path. Make wind, vegetation, clouds, waves, wakes and shadows periodic too. Carry wake history across the seam. An actor that leaves the frame must physically complete its route.

## Cinematic flight

Start above the timing line, fly a low line down the outside of the first reach, cut across the lagoon away from the race, rise through the desert pass and descend along the back of the spectator knolls to the timing line.

**Keep the camera FLAT, with ONLY tilting UP and DOWN, and TURNING LEFT and RIGFHT; keep camera motion SMOOTH and AVOID any SHARP TURNS or SNAPPING*

Start with **Cinematic** on. Fly the complete route on a smooth closed 3D path in one uninterrupted take. Use foreground parallax, changes of altitude and deliberate reveals. Match position, heading, speed, bank and lens across the seam. In Manual, keep the camera on its safe flight path while drag adjusts the view and wheel or pinch changes the lens. Re-enable Cinematic with a gentle return to the authored framing. **Pause** holds the master clock for inspection. **Reset View** restarts the complete take.

## What to check

Arrange a downwind turn beside the lagoon so the sails refill one after another. Wheel rotation must track ground speed and the main hull must clear the terrain even where the course crosses a slight salt ridge.

Check the camera’s near plane at its widest lens and each actor’s full swept volume between waypoints, including the last-to-first segment. Test against solid terrain, trees, rocks, walls, buildings and the other actors at the same instant. Include limbs and carried gear. Keep intended contacts stable and reroute any segment that clips. Inspect the water at grazing angles at both crest and trough. Compare equivalent frames from two full laps and step through the seam.

## Output

Return only one complete, self-contained HTML file that opens locally and runs offline. Inline the actual Three.js runtime, JavaScript, shaders, styles and controls. Generate all meshes, textures, skies and any sound procedurally from a fixed seed. Use no external assets, downloads or companion files. Fill the window, handle resize, instance repeated details and cap pixel ratio for smooth playback.