# The Horn Road of Weissgrund

Build an alpine valley around a mountain music gathering. The horn players stand in separate clearings along a flowered ridge road, above lakeside boathouses and a timber-trestle foot crossing at the valley’s far end.

## World and daylight

Build a full-scale, photorealistic Three.js scene in perspective. Space the named locations far enough apart for the viewer to travel through them. Give close objects backs and thickness, carry detail around bends and extend the landscape to the visible horizon in every direction the flight reveals.

Set a crisp late-summer morning with small fair-weather clouds and blue distance haze. Give the wooden horns individually shaped bells, hand-wrapped tubing and contact with the turf. Keep foreground meadow flowers sparse enough for real grass structure to show.

## Water and wind

The long mountain lake is one surface continuing under the timber crossing. The upper wind first ripples a near-shore band then spreads over deeper open water. A lee behind the boathouses preserves long warm reflections of planks and roofs.

Use exactly one stationary water object for the entire scene, a single connected, indexed Three.js mesh with shared vertices. Fix its world transform, footprint and mean level. Extend it under the banks and beyond the longest view. Where it meets land, keep terrain and water overlapping even at maximum trough. Animate waves by bounded vertical displacement and surface shading. Paint foam and wakes on that same mesh. No separate tiles or water strips. At every phase there must be zero visible gaps at the shoreline or inside the water surface.

## People, wildlife and motion

Three musicians take turns lifting their posture and breathing through a repeating musical phrase. A dairyman and two cows walk the lower meadow circuit at different fixed spacings, with real hoof and foot contacts. Keep horns and players off both routes and the camera path.

Choreograph every moving element on one fixed **96-second master loop**, driven by elapsed simulation time. At 96 seconds every actor, prop and effect must match its opening position, orientation, pose and velocity. Fit whole stride, wheel or wingbeat cycles to each applicable path. Make wind, vegetation, clouds, waves, wakes and shadows periodic too. Carry wake history across the seam. An actor that leaves the frame must physically complete its route.

## Cinematic flight

Begin at the ridge-road gate, fly outside the clearings towards the last horn, drop down a meadow corridor to the boathouses, skim the open lake, pass through the broad centre span and climb the opposite slope back to the gate.

**Keep the camera FLAT, with ONLY tilting UP and DOWN, and TURNING LEFT and RIGFHT; keep camera motion SMOOTH and AVOID any SHARP TURNS or SNAPPING*

Start with **Cinematic** on. Fly the complete route on a smooth closed 3D path in one uninterrupted take. Use foreground parallax, changes of altitude and deliberate reveals. Match position, heading, speed, bank and lens across the seam. In Manual, keep the camera on its safe flight path while drag adjusts the view and wheel or pinch changes the lens. Re-enable Cinematic with a gentle return to the authored framing. **Pause** holds the master clock for inspection. **Reset View** restarts the complete take.

## What to check

Time a bright cloud opening to reach the third player as the far side of the lake comes into view. If audio is used, schedule the repeated calls and their quiet, finite echoes on the same master period.

Check the camera’s near plane at its widest lens and each actor’s full swept volume between waypoints, including the last-to-first segment. Test against solid terrain, trees, rocks, walls, buildings and the other actors at the same instant. Include limbs and carried gear. Keep intended contacts stable and reroute any segment that clips. Inspect the water at grazing angles at both crest and trough. Compare equivalent frames from two full laps and step through the seam.

## Output

Return only one complete, self-contained HTML file that opens locally and runs offline. Inline the actual Three.js runtime, JavaScript, shaders, styles and controls. Generate all meshes, textures, skies and any sound procedurally from a fixed seed. Use no external assets, downloads or companion files. Fill the window, handle resize, instance repeated details and cap pixel ratio for smooth playback.