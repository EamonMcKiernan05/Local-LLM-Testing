# The Indigomakers’ Kasbah

Create an inhabited walled town built above a broad desert river. Deep-blue patterned cloth hangs from high rails in the dye quarter, visible from the river gate all the way to the terraced citadel.

## World and daylight

Build a full-scale, photorealistic Three.js scene in perspective. Space the named locations far enough apart for the viewer to travel through them. Give close objects backs and thickness, carry detail around bends and extend the landscape to the visible horizon in every direction the flight reveals.

Use warm late-afternoon light with blue sky fill inside the narrow streets. Lay out a river ramp, a vaulted public passage, a palm square and terraced fields beyond the walls. Make streets and doorways human-sized. Hang cloth at the sides while keeping the designated flight passage open.

## Water and wind

The river threads beneath the town walls and surrounds a long sandbar. Carry the bank reflections into the shallow margins with depth-dependent colour. Along the ramp, wind moves riverside grass, palm fronds and the unfurled cloth at visibly different rates.

Use exactly one stationary water object for the entire scene, a single connected, indexed Three.js mesh with shared vertices. Fix its world transform, footprint and mean level. Extend it under the banks and beyond the longest view. Where it meets land, keep terrain and water overlapping even at maximum trough. Animate waves by bounded vertical displacement and surface shading. Paint foam and wakes on that same mesh. No separate tiles or water strips. At every phase there must be zero visible gaps at the shoreline or inside the water surface.

## People, wildlife and motion

Two dyers carry one folded bolt around a clear courtyard loop, keeping both grips attached and paths offset. A donkey and handler walk a separate date-palm circuit with room for both bodies at corners. A ferryman poles a skiff around the sandbar on another fixed loop.

Choreograph every moving element on one fixed **96-second master loop**, driven by elapsed simulation time. At 96 seconds every actor, prop and effect must match its opening position, orientation, pose and velocity. Fit whole stride, wheel or wingbeat cycles to each applicable path. Make wind, vegetation, clouds, waves, wakes and shadows periodic too. Carry wake history across the seam. An actor that leaves the frame must physically complete its route.

## Cinematic flight

Leave the river gate, follow the ramp through the vaulted public passage, rise above the palm square, circle the citadel by its outer terrace and sweep down the opposite riverbank to approach the gate from the water.

**Keep the camera FLAT, with ONLY tilting UP and DOWN, and TURNING LEFT and RIGFHT; keep camera motion SMOOTH and AVOID any SHARP TURNS or SNAPPING*

Start with **Cinematic** on. Fly the complete route on a smooth closed 3D path in one uninterrupted take. Use foreground parallax, changes of altitude and deliberate reveals. Match position, heading, speed, bank and lens across the seam. In Manual, keep the camera on its safe flight path while drag adjusts the view and wheel or pinch changes the lens. Re-enable Cinematic with a gentle return to the authored framing. **Pause** holds the master clock for inspection. **Reset View** restarts the complete take.

## What to check

During the final approach the same blue cloth appears above the gate and distorted below it in the water. Check the donkey’s loaded panniers and the full width of the bolt at the courtyard corners, including between animation keyframes.

Check the camera’s near plane at its widest lens and each actor’s full swept volume between waypoints, including the last-to-first segment. Test against solid terrain, trees, rocks, walls, buildings and the other actors at the same instant. Include limbs and carried gear. Keep intended contacts stable and reroute any segment that clips. Inspect the water at grazing angles at both crest and trough. Compare equivalent frames from two full laps and step through the seam.

## Output

Return only one complete, self-contained HTML file that opens locally and runs offline. Inline the actual Three.js runtime, JavaScript, shaders, styles and controls. Generate all meshes, textures, skies and any sound procedurally from a fixed seed. Use no external assets, downloads or companion files. Fill the window, handle resize, instance repeated details and cap pixel ratio for smooth playback.