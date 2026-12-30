# The Cloud Shadow Sundial

Raise a little brass sundial on a perfectly grassed island in a round ornamental lake. The dial tells whether the sunlight changed direction or merely disappeared behind a passing cloud.

## The miniature

Make a photorealistic real-time Three.js mini-world diorama. Give the bounded landscape a connected top, volumetric sides and a finished back. Compose it to fill roughly three quarters of the opening view. Use one daylight sun, soft sky fill and contact shadows consistent with terrain and structures. Build a thick circular shore, a short stone causeway, carved hour marks, a trimmed hedge with one gap and a patch of much taller uncut grass. Give the sundial a physically modelled triangular gnomon.

## Daylight and materials

Use a clear sunny afternoon with a single large cumulus body at a believable height above the miniature. Keep sky fill inside the moving shade. Wind should leave a smoother patch of water on the hedge’s lee side.

## Environmental motion

- Project cloud density down the sun rays so shade moves across land and water together. As direct light fades, the gnomon shadow loses contrast and the water’s sun glitter dims. Neither should rotate with the cloud.
- Make a gust move through the grass from a different bearing. Long blades create a finer glint travelling inside the broader cloud shade. The sundial hand and stone pier remain rigid.

## Cinematic camera

Start at the causeway with the gnomon shadow falling away from the nearest marker. The shadow should occupy the same real paving stone from every camera bearing.

Start with **Cinematic** on. Move the camera through a continuous **360° orbit** around a fixed point at the visual centre of the diorama, one full revolution about every 90 seconds. Use an elevated orthographic three-quarter view, stable radius, level horizon and constant angular speed through the loop seam. Keep the entire miniature framed with a little sky or breathing room on every bearing. Keep terrain, sunlight, weather and simulation in world coordinates.

Show a labelled **Cinematic** toggle. Dragging takes over with damped manual orbit. Wheel or pinch zooms within bounds. Re-enabling Cinematic eases back onto the circle from the current bearing. **Reset View** restores the opening composition. Camera controls must preserve the current physical state.

## Physics check

Add controls for “Pass cloud” and “Advance sun”. Only advancing the sun moves the gnomon shadow’s direction. Passing the cloud should instead make the same marked time harder to see.

## Build and output

Deliver one self-contained HTML file that opens locally and works offline. Inline the actual Three.js runtime, scene code, shaders, UI and styles. Generate every mesh, texture, sky, reflection environment and particle in code. Use no external assets, runtime downloads, companion files or build step for the viewer.

Use a fixed seed for placement and repeatable forcing. Advance physics independently of render rate. Instance fine vegetation, reuse particles and cap pixel ratio. Start with the scene alive and demonstrate its main event automatically. Allow the viewer to repeat the physics check. If browser testing is available, inspect the event from both sides and run Cinematic through a complete revolution and a manual takeover. Return only the finished HTML.

DO NOT TOUCH OR LOOK AT ANY FILES OUTSIDE THIS WORKSPACE OR IN ANY OTHER DSH WORKSPACES. DO NOT READ OR COPY CODE FROM ANY OTHER WORKSPACES.