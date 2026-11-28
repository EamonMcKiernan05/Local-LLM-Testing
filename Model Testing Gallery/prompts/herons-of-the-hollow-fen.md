# Herons of the Hollow Fen

Build a full fenland reserve where a boardwalk leads out of wet pasture, through a heronry of tall alders, and onto a shallow fenland lake known locally as the broad. A reed thatcher’s abandoned timber barge marks the boundary between trees and open water.

## World and daylight

Build a full-scale, photorealistic Three.js scene in perspective. Space the named locations far enough apart for the viewer to travel through them. Give close objects backs and thickness, carry detail around bends and extend the landscape to the visible horizon in every direction the flight reveals.

Use pearly morning light warming over the canopy. Model a scattering of stick nests, sloping alder trunks and the dry mown strip alongside the visitor centre. The waterway must continue right through the forest into the broad with marsh ground closing around it.

## Water and wind

On the broad, wind makes short wavelets. Under the alders, shelter quiets the water so the barge reflection sharpens. Carry a periodic gust through real reed clusters with a delay from the open-water edge to the protected boardwalk side.

Use exactly one stationary water object for the entire scene, a single connected, indexed Three.js mesh with shared vertices. Fix its world transform, footprint and mean level. Extend it under the banks and beyond the longest view. Where it meets land, keep terrain and water overlapping even at maximum trough. Animate waves by bounded vertical displacement and surface shading. Paint foam and wakes on that same mesh. No separate tiles or water strips. At every phase there must be zero visible gaps at the shoreline or inside the water surface.

## People, wildlife and motion

One adult heron flies a full loop from a nest, around a feeding cove, then back to the same perch with a timed flare and folded wings. A second heron stays at its own nest. Two birdwatchers walk a broad boardwalk circuit at a fixed separation while the barge rocks against its mooring.

Choreograph every moving element on one fixed **96-second master loop**, driven by elapsed simulation time. At 96 seconds every actor, prop and effect must match its opening position, orientation, pose and velocity. Fit whole stride, wheel or wingbeat cycles to each applicable path. Make wind, vegetation, clouds, waves, wakes and shadows periodic too. Carry wake history across the seam. An actor that leaves the frame must physically complete its route.

## Cinematic flight

Start at the visitor-centre corner, follow the empty side of the boardwalk, slip through a surveyed canopy gap, descend along the outer side of the barge, cross the broad, then climb over the wet pasture to the centre.

Start with **Cinematic** on. Fly the complete route on a smooth closed 3D path in one uninterrupted take. Use foreground parallax, changes of altitude and deliberate reveals. Match position, heading, speed, bank and lens across the seam. In Manual, keep the camera on its safe flight path while drag adjusts the view and wheel or pinch changes the lens. Re-enable Cinematic with a gentle return to the authored framing. **Pause** holds the master clock for inspection. **Reset View** restarts the complete take.

## What to check

Arrange one view where the returning heron’s wing briefly overlaps the barge by perspective. In world space its wingtip must clear the mast and nearby branches through the whole approach and landing.

Check the camera’s near plane at its widest lens and each actor’s full swept volume between waypoints, including the last-to-first segment. Test against solid terrain, trees, rocks, walls, buildings and the other actors at the same instant. Include limbs and carried gear. Keep intended contacts stable and reroute any segment that clips. Inspect the water at grazing angles at both crest and trough. Compare equivalent frames from two full laps and step through the seam.

## Output

Return only one complete, self-contained HTML file that opens locally and runs offline. Inline the actual Three.js runtime, JavaScript, shaders, styles and controls. Generate all meshes, textures, skies and any sound procedurally from a fixed seed. Use no external assets, downloads or companion files. Fill the window, handle resize, instance repeated details and cap pixel ratio for smooth playback.