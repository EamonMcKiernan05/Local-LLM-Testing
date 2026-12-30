# The Meadow of Balanced Stones

Create a vast outdoor sculpture walk on a grassy headland. Real suspended granite boulders turn on balanced steel arms above the footpaths. The sea inlet below reflects the lowest sculpture between two fixed stone piers.

## World and daylight

Build a full-scale, photorealistic Three.js scene in perspective. Space the named locations far enough apart for the viewer to travel through them. Give close objects backs and thickness, carry detail around bends and extend the landscape to the visible horizon in every direction the flight reveals.

Use clear golden-hour side light. Give the rocks weathered crystalline surfaces and enough chipped edges to show their true thickness. Each arm has a visible bearing and counterweight. Model the whole descending walk, its lookout and the coastal return road.

## Water and wind

The inlet continues beneath the lowest lookout and connects directly to the outer sea. Wind lies lightly on sheltered water, while the outer fetch builds more pronounced wavelets. The same gust should arrive over near grass before it reaches the high steel vanes.

Use exactly one stationary water object for the entire scene, a single connected, indexed Three.js mesh with shared vertices. Fix its world transform, footprint and mean level. Extend it under the banks and beyond the longest view. Where it meets land, keep terrain and water overlapping even at maximum trough. Animate waves by bounded vertical displacement and surface shading. Paint foam and wakes on that same mesh. No separate tiles or water strips. At every phase there must be zero visible gaps at the shoreline or inside the water surface.

## People, wildlife and motion

Drive each balanced assembly through a small repeatable angular response to the gust, allowing the heavier arm to lag. Two visitors walk a figure eight on marked paths at different phases, occupying different branches at the crossover. Keep all arcs above or outside pedestrian space.

Choreograph every moving element on one fixed **96-second master loop**, driven by elapsed simulation time. At 96 seconds every actor, prop and effect must match its opening position, orientation, pose and velocity. Fit whole stride, wheel or wingbeat cycles to each applicable path. Make wind, vegetation, clouds, waves, wakes and shadows periodic too. Carry wake history across the seam. An actor that leaves the frame must physically complete its route.

## Cinematic flight

Start at the upper entry stones, fly along the open middle of the descending walk, pass to the safe side of the largest arm, sweep out along the inlet, climb above the coastal road and return around the upper entry.

**Keep the camera FLAT, with ONLY tilting UP and DOWN, and TURNING LEFT and RIGFHT; keep camera motion SMOOTH and AVOID any SHARP TURNS or SNAPPING*

Start with **Cinematic** on. Fly the complete route on a smooth closed 3D path in one uninterrupted take. Use foreground parallax, changes of altitude and deliberate reveals. Match position, heading, speed, bank and lens across the seam. In Manual, keep the camera on its safe flight path while drag adjusts the view and wheel or pinch changes the lens. Re-enable Cinematic with a gentle return to the authored framing. **Pause** holds the master clock for inspection. **Reset View** restarts the complete take.

## What to check

At the lowest arm, the boulder, its shadow on the grass and its reflection in the inlet should make three different paths from the camera’s perspective. Check the counterweight side as carefully as the showpiece boulder.

Check the camera’s near plane at its widest lens and each actor’s full swept volume between waypoints, including the last-to-first segment. Test against solid terrain, trees, rocks, walls, buildings and the other actors at the same instant. Include limbs and carried gear. Keep intended contacts stable and reroute any segment that clips. Inspect the water at grazing angles at both crest and trough. Compare equivalent frames from two full laps and step through the seam.

## Output

Return only one complete, self-contained HTML file that opens locally and runs offline. Inline the actual Three.js runtime, JavaScript, shaders, styles and controls. Generate all meshes, textures, skies and any sound procedurally from a fixed seed. Use no external assets, downloads or companion files. Fill the window, handle resize, instance repeated details and cap pixel ratio for smooth playback.

DO NOT TOUCH OR LOOK AT ANY FILES OUTSIDE THIS WORKSPACE OR IN ANY OTHER DSH WORKSPACES. DO NOT READ OR COPY CODE FROM ANY OTHER WORKSPACES.