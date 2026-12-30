# The Cloud-Combing Saddle

Build two miniature mountain teeth joined by a grassy saddle. A bank of sea mist pushes through a mesh fog collector and feeds a tiny stone drinking trough on an otherwise dry ridge.

## The miniature

Make a photorealistic real-time Three.js mini-world diorama. Give the bounded landscape a connected top, volumetric sides and a finished back. Compose it to fill roughly three quarters of the opening view. Use one daylight sun, soft sky fill and contact shadows consistent with terrain and structures. Give the saddle three staggered mesh frames on guy lines, a covered gutter, a standpipe and a dusty boot path to the trough. Shape the mountain teeth so the mist has to squeeze through a visible gap.

## Daylight and materials

Use the hour after sunrise with the sun off to one side. The mist glows most where the view looks towards the sun. Fine wet mesh catches tiny highlights while scrub on the lee side remains clear and dry.

## Environmental motion

- Advect a shallow bank of mist up the windward slope. At the mesh, place beads where the moist air crosses the fibres. Small beads coalesce until they can slide into the sloping gutter.
- Accumulate captured water before sending droplets from the spout. After the bank passes, the slope clears first and the spout continues to drip briefly. Grass pressed down in the gap eases back as the gust passes.

## Cinematic camera

Start diagonally across the saddle with the net visible edge-on against one peak and the trough in sunshine. Build the rear slope so mist entering the model remains readable during the orbit.

Start with **Cinematic** on. Move the camera through a continuous **360° orbit** around a fixed point at the visual centre of the diorama, one full revolution about every 90 seconds. Use an elevated orthographic three-quarter view, stable radius, level horizon and constant angular speed through the loop seam. Keep the entire miniature framed with a little sky or breathing room on every bearing. Keep terrain, sunlight, weather and simulation in world coordinates.

Show a labelled **Cinematic** toggle. Dragging takes over with damped manual orbit. Wheel or pinch zooms within bounds. Re-enabling Cinematic eases back onto the circle from the current bearing. **Reset View** restores the opening composition. Camera controls must preserve the current physical state.

## Physics check

Add “Send mist bank”. A dry collector stays quiet until droplets reach the gutter. The last spout drip should fall after the air has already cleared the ridge.

## Build and output

Deliver one self-contained HTML file that opens locally and works offline. Inline the actual Three.js runtime, scene code, shaders, UI and styles. Generate every mesh, texture, sky, reflection environment and particle in code. Use no external assets, runtime downloads, companion files or build step for the viewer.

Use a fixed seed for placement and repeatable forcing. Advance physics independently of render rate. Instance fine vegetation, reuse particles and cap pixel ratio. Start with the scene alive and demonstrate its main event automatically. Allow the viewer to repeat the physics check. If browser testing is available, inspect the event from both sides and run Cinematic through a complete revolution and a manual takeover. Return only the finished HTML.

DO NOT TOUCH OR LOOK AT ANY FILES OUTSIDE THIS WORKSPACE OR IN ANY OTHER DSH WORKSPACES. DO NOT READ OR COPY CODE FROM ANY OTHER WORKSPACES.