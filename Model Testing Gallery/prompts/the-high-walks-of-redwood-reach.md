# The High Walks of Redwood Reach

Build a Pacific redwood valley from forest floor to canopy. An accessible timber walkway climbs through several platforms above a broad river bend, while an old forestry station sits in the sunlit clearing on the opposite bank.

## World and daylight

Build a full-scale, photorealistic Three.js scene in perspective. Space the named locations far enough apart for the viewer to travel through them. Give close objects backs and thickness, carry detail around bends and extend the landscape to the visible horizon in every direction the flight reveals.

Use afternoon sun shafts through actual canopy gaps. Give redwood trunks deep longitudinal furrows, red-brown reflected light close to the bark and believable root flares at ground level. Ferns occupy sheltered shade, giving way to fine meadow grasses at the open station.

## Water and wind

The river fills its full channel beneath a high suspension crossing. Use its lit outer bend to reflect the bright canopy and its shaded inner bend to reveal submerged gravel at the shore. Only the exposed clearing gets a substantial crosswind ripple field.

Use exactly one stationary water object for the entire scene, a single connected, indexed Three.js mesh with shared vertices. Fix its world transform, footprint and mean level. Extend it under the banks and beyond the longest view. Where it meets land, keep terrain and water overlapping even at maximum trough. Animate waves by bounded vertical displacement and surface shading. Paint foam and wakes on that same mesh. No separate tiles or water strips. At every phase there must be zero visible gaps at the shoreline or inside the water surface.

## People, wildlife and motion

A wheelchair user makes a closed accessible route over the ramp and around two broad platforms. Match wheels and hand pushes to speed and gradient. A guide walks a distinct lower loop while a squirrel circles a separate mapped bough circuit. Keep the camera out of all three corridors.

Choreograph every moving element on one fixed **96-second master loop**, driven by elapsed simulation time. At 96 seconds every actor, prop and effect must match its opening position, orientation, pose and velocity. Fit whole stride, wheel or wingbeat cycles to each applicable path. Make wind, vegetation, clouds, waves, wakes and shadows periodic too. Carry wake history across the seam. An actor that leaves the frame must physically complete its route.

## Cinematic flight

Start by the forestry station, cross the river below the high bridge deck, ascend through a broad gap beside the ramp, turn around the upper crown opening and descend down a second open glade to the station.

**Keep the camera FLAT, with ONLY tilting UP and DOWN, and TURNING LEFT and RIGFHT; keep camera motion SMOOTH and AVOID any SHARP TURNS or SNAPPING*

Start with **Cinematic** on. Fly the complete route on a smooth closed 3D path in one uninterrupted take. Use foreground parallax, changes of altitude and deliberate reveals. Match position, heading, speed, bank and lens across the seam. In Manual, keep the camera on its safe flight path while drag adjusts the view and wheel or pinch changes the lens. Re-enable Cinematic with a gentle return to the authored framing. **Pause** holds the master clock for inspection. **Reset View** restarts the complete take.

## What to check

The route should reveal the wheelchair user twice from very different heights. Check the outer hand, push rim and footrest against rail posts on both curves, and ensure the ramp fixtures never enter the camera’s near plane.

Check the camera’s near plane at its widest lens and each actor’s full swept volume between waypoints, including the last-to-first segment. Test against solid terrain, trees, rocks, walls, buildings and the other actors at the same instant. Include limbs and carried gear. Keep intended contacts stable and reroute any segment that clips. Inspect the water at grazing angles at both crest and trough. Compare equivalent frames from two full laps and step through the seam.

## Output

Return only one complete, self-contained HTML file that opens locally and runs offline. Inline the actual Three.js runtime, JavaScript, shaders, styles and controls. Generate all meshes, textures, skies and any sound procedurally from a fixed seed. Use no external assets, downloads or companion files. Fill the window, handle resize, instance repeated details and cap pixel ratio for smooth playback.

DO NOT TOUCH OR LOOK AT ANY FILES OUTSIDE THIS WORKSPACE OR IN ANY OTHER DSH WORKSPACES. DO NOT READ OR COPY CODE FROM ANY OTHER WORKSPACES.