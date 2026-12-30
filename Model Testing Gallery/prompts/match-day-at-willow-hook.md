# Match Day at Willow Hook

Build an entire riverside cricket ground, from its pavilion and grass terraces to a practice strip, a willow avenue and the main green. Stage one convincing practice delivery that returns the ball to the bowler each time.

## World and daylight

Build a full-scale, photorealistic Three.js scene in perspective. Space the named locations far enough apart for the viewer to travel through them. Give close objects backs and thickness, carry detail around bends and extend the landscape to the visible horizon in every direction the flight reveals.

Use a clear golden afternoon. Cutting stripes should reflect mowing direction in individually tapered grass. Keep the bare wicket dry and dusty, the outfield green and the riverside bank long enough to bend in a breeze.

## Water and wind

The river makes a large outside bend beyond the boundary rope. Show small wind ripples, a slower near-bank eddy beside the scorer’s hut and willow branches reflected to the actual waterline. Carry the same gust through tall reeds, flags and the outfield at different amplitudes.

Use exactly one stationary water object for the entire scene, a single connected, indexed Three.js mesh with shared vertices. Fix its world transform, footprint and mean level. Extend it under the banks and beyond the longest view. Where it meets land, keep terrain and water overlapping even at maximum trough. Animate waves by bounded vertical displacement and surface shading. Paint foam and wakes on that same mesh. No separate tiles or water strips. At every phase there must be zero visible gaps at the shoreline or inside the water surface.

## People, wildlife and motion

Choreograph the bowler’s run-up, legal release, bounce, defensive stroke, fielder’s pickup and return throw to the bowler’s hand. Everyone walks a clear reset route to their original feet and pose. Show the ball on the correct side of each hand and bat at release or contact.

Choreograph every moving element on one fixed **96-second master loop**, driven by elapsed simulation time. At 96 seconds every actor, prop and effect must match its opening position, orientation, pose and velocity. Fit whole stride, wheel or wingbeat cycles to each applicable path. Make wind, vegetation, clouds, waves, wakes and shadows periodic too. Carry wake history across the seam. An actor that leaves the frame must physically complete its route.

## Cinematic flight

Start at the scorer’s porch, fly along the willow avenue, turn above the practice nets, cross the boundary outside the active ball corridor, sweep behind the wicket from well above the players and return over the river bend to the porch.

**Keep the camera FLAT, with ONLY tilting UP and DOWN, and TURNING LEFT and RIGFHT; keep camera motion SMOOTH and AVOID any SHARP TURNS or SNAPPING*

Start with **Cinematic** on. Fly the complete route on a smooth closed 3D path in one uninterrupted take. Use foreground parallax, changes of altitude and deliberate reveals. Match position, heading, speed, bank and lens across the seam. In Manual, keep the camera on its safe flight path while drag adjusts the view and wheel or pinch changes the lens. Re-enable Cinematic with a gentle return to the authored framing. **Pause** holds the master clock for inspection. **Reset View** restarts the complete take.

## What to check

Arrange the flight so the ball and its shadow converge at the first bounce. Follow the return throw and recovery walk until the bowler holds the same ball and every fielder is in position for the next run-up.

Check the camera’s near plane at its widest lens and each actor’s full swept volume between waypoints, including the last-to-first segment. Test against solid terrain, trees, rocks, walls, buildings and the other actors at the same instant. Include limbs and carried gear. Keep intended contacts stable and reroute any segment that clips. Inspect the water at grazing angles at both crest and trough. Compare equivalent frames from two full laps and step through the seam.

## Output

Return only one complete, self-contained HTML file that opens locally and runs offline. Inline the actual Three.js runtime, JavaScript, shaders, styles and controls. Generate all meshes, textures, skies and any sound procedurally from a fixed seed. Use no external assets, downloads or companion files. Fill the window, handle resize, instance repeated details and cap pixel ratio for smooth playback.

DO NOT TOUCH OR LOOK AT ANY FILES OUTSIDE THIS WORKSPACE OR IN ANY OTHER DSH WORKSPACES. DO NOT READ OR COPY CODE FROM ANY OTHER WORKSPACES.