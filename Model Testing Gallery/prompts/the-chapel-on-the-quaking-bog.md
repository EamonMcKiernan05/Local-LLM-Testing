# The Chapel on the Quaking Bog

Build a tiny board chapel on a floating mat of peat. A bell-ringer crosses from solid ground, and each footfall travels as a gentle heave through the grassy mat.

## The miniature

Make a photorealistic real-time Three.js mini-world diorama. Give the bounded landscape a connected top, volumetric sides and a finished back. Compose it to fill roughly three quarters of the opening view. Use one daylight sun, soft sky fill and contact shadows consistent with terrain and structures. Show a wedge cut from a dark lake, a coherent fibrous mat extending from one bank and a narrow water slit at its free edge. Give the chapel four timber piles passing through the mat to the firm bed. Use a hinged threshold from mat to floor.

## Daylight and materials

Light it in clear northern morning sun. Pale birch trunks and a yellow-painted door stand out against the dark peat. Cotton grass and reflected clouds give two ways to read very small changes of slope.

## Environmental motion

- Use a coarse flexible buoyant surface for the mat with a firm boundary at the bank. Apply the walker’s load at the actual feet. Damped deformation travels into the grass and sets adjacent open water moving at the free edge.
- Keep chapel piles in earth coordinates. Near the door the floating approach should sink slightly below the fixed threshold and then rebound as the walker steps onto the chapel floor. Blades bend in wind on top of the moving ground.

## Cinematic camera

Open facing the yellow door from above the visible mat edge. Show the submerged support piles from one quarter of the orbit and the path of bent grass from another.

Start with **Cinematic** on. Move the camera through a continuous **360° orbit** around a fixed point at the visual centre of the diorama, one full revolution about every 90 seconds. Use an elevated orthographic three-quarter view, stable radius, level horizon and constant angular speed through the loop seam. Keep the entire miniature framed with a little sky or breathing room on every bearing. Keep terrain, sunlight, weather and simulation in world coordinates.

Show a labelled **Cinematic** toggle. Dragging takes over with damped manual orbit. Wheel or pinch zooms within bounds. Re-enabling Cinematic eases back onto the circle from the current bearing. **Reset View** restores the opening composition. Camera controls must preserve the current physical state.

## Physics check

Add “Cross again”. The last foot leaving the peat should release a wave that travels away from the chapel. The bell tower should stay level throughout.

## Build and output

Deliver one self-contained HTML file that opens locally and works offline. Inline the actual Three.js runtime, scene code, shaders, UI and styles. Generate every mesh, texture, sky, reflection environment and particle in code. Use no external assets, runtime downloads, companion files or build step for the viewer.

Use a fixed seed for placement and repeatable forcing. Advance physics independently of render rate. Instance fine vegetation, reuse particles and cap pixel ratio. Start with the scene alive and demonstrate its main event automatically. Allow the viewer to repeat the physics check. If browser testing is available, inspect the event from both sides and run Cinematic through a complete revolution and a manual takeover. Return only the finished HTML.