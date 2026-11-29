# The Circus on the Water Meadows

Create a travelling circus pitched on a wide summer meadow beside a slow river. A high-sided canvas big top has two open vehicle entrances. Performer wagons, a horse-exercise ring and a flower-strewn bank extend along the full site.

## World and daylight

Build a full-scale, photorealistic Three.js scene in perspective. Space the named locations far enough apart for the viewer to travel through them. Give close objects backs and thickness, carry detail around bends and extend the landscape to the visible horizon in every direction the flight reveals.

Use low summer sun passing through undyed canvas and casting warm transmitted light under the tent. Outside, longer grass bends more than the trampled ring and packed routes between wagons. Preserve the actual ropes and pegs at the skirt.

## Water and wind

The river borders the whole camp and turns behind a willow spit. Its open bend takes wind ripples while the lee holds the bright tent reflection. Movement of a single cloud should dim canvas, water highlights and unshaded grass together.

Use exactly one stationary water object for the entire scene, a single connected, indexed Three.js mesh with shared vertices. Fix its world transform, footprint and mean level. Extend it under the banks and beyond the longest view. Where it meets land, keep terrain and water overlapping even at maximum trough. Animate waves by bounded vertical displacement and surface shading. Paint foam and wakes on that same mesh. No separate tiles or water strips. At every phase there must be zero visible gaps at the shoreline or inside the water surface.

## People, wildlife and motion

Two aerialists perform synchronized closed swings on separate trapezes inside the high ring. A groom leads a pony around the fenced exercise loop and a juggler recycles three clubs through a repeatable pattern. Keep all flight and body envelopes separated from ropes, wagons and each other.

Choreograph every moving element on one fixed **96-second master loop**, driven by elapsed simulation time. At 96 seconds every actor, prop and effect must match its opening position, orientation, pose and velocity. Fit whole stride, wheel or wingbeat cycles to each applicable path. Make wind, vegetation, clouds, waves, wakes and shadows periodic too. Carry wake history across the seam. An actor that leaves the frame must physically complete its route.

## Cinematic flight

Open outside the ticket wagon, fly through one vehicle entrance along the empty spectator-side aisle below and outside the trapeze volume, exit the second entrance, climb over the flower bank, then follow the river and wagon lane back to the ticket wagon.

**Keep the camera FLAT, with ONLY tilting UP and DOWN, and TURNING LEFT and RIGFHT; keep camera motion SMOOTH and AVOID any SHARP TURNS or SNAPPING*

Start with **Cinematic** on. Fly the complete route on a smooth closed 3D path in one uninterrupted take. Use foreground parallax, changes of altitude and deliberate reveals. Match position, heading, speed, bank and lens across the seam. In Manual, keep the camera on its safe flight path while drag adjusts the view and wheel or pinch changes the lens. Re-enable Cinematic with a gentle return to the authored framing. **Pause** holds the master clock for inspection. **Reset View** restarts the complete take.

## What to check

During the tent pass the two trapezes should separate against the high glowing canvas. Inspect the pony’s inside shoulder on the ring and the club arcs near wagon roofs. At the seam all clubs must occupy their original hands or airborne states.

Check the camera’s near plane at its widest lens and each actor’s full swept volume between waypoints, including the last-to-first segment. Test against solid terrain, trees, rocks, walls, buildings and the other actors at the same instant. Include limbs and carried gear. Keep intended contacts stable and reroute any segment that clips. Inspect the water at grazing angles at both crest and trough. Compare equivalent frames from two full laps and step through the seam.

## Output

Return only one complete, self-contained HTML file that opens locally and runs offline. Inline the actual Three.js runtime, JavaScript, shaders, styles and controls. Generate all meshes, textures, skies and any sound procedurally from a fixed seed. Use no external assets, downloads or companion files. Fill the window, handle resize, instance repeated details and cap pixel ratio for smooth playback.