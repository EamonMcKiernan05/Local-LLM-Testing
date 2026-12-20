# Alder Island Chain Ferry

Create a miniature river crossing with a hand-worked chain ferry, one gravel island and two landings cut from opposite grassy banks.

## The miniature

Make a photorealistic real-time Three.js mini-world diorama. Give the bounded landscape a connected top, volumetric sides and a finished back. Compose it to fill roughly three quarters of the opening view. Use one daylight sun, soft sky fill and contact shadows consistent with terrain and structures. Put a ferryman, a red handcart and paired gateposts on a flat punt. Hang the chain over a guide wheel and visibly down into water. Cut the land between old channel and new channel like a forked loaf.

## Daylight and materials

Use warm slanting daylight and a few broken cloud reflections. Cold green shadows sit under alder roots, and the ferryman casts a legible little shadow on wet boards.

## Environmental motion

- Combine crossing speed with downstream water speed to shape the punt’s wake. Keep the punt constrained to the crossing, with believable sag in the slack portion of the chain. Water pushes harder on its upstream face.
- When the punt stops midstream, the chain wheel stops turning but a wake persists in flowing water. Let the detached wake drift on until it hits the gravel point. Reeds planted along the slack channel experience a weaker current.

## Cinematic camera

Begin above the landing with the cart in silhouette. Fit both ends of the chain and the fork of water inside the same orbit radius.

Start with **Cinematic** on. Move the camera through a continuous **360° orbit** around a fixed point at the visual centre of the diorama, one full revolution about every 90 seconds. Use an elevated orthographic three-quarter view, stable radius, level horizon and constant angular speed through the loop seam. Keep the entire miniature framed with a little sky or breathing room on every bearing. Keep terrain, sunlight, weather and simulation in world coordinates.

Show a labelled **Cinematic** toggle. Dragging takes over with damped manual orbit. Wheel or pinch zooms within bounds. Re-enabling Cinematic eases back onto the circle from the current bearing. **Reset View** restores the opening composition. Camera controls must preserve the current physical state.

## Physics check

Give the viewer “Hold ferry”. Distinguish the moving wake already downstream from the smaller steady disturbance anchored to the stopped hull. Resuming the crossing takes slack up progressively.

## Build and output

Deliver one self-contained HTML file that opens locally and works offline. Inline the actual Three.js runtime, scene code, shaders, UI and styles. Generate every mesh, texture, sky, reflection environment and particle in code. Use no external assets, runtime downloads, companion files or build step for the viewer.

Use a fixed seed for placement and repeatable forcing. Advance physics independently of render rate. Instance fine vegetation, reuse particles and cap pixel ratio. Start with the scene alive and demonstrate its main event automatically. Allow the viewer to repeat the physics check. If browser testing is available, inspect the event from both sides and run Cinematic through a complete revolution and a manual takeover. Return only the finished HTML.