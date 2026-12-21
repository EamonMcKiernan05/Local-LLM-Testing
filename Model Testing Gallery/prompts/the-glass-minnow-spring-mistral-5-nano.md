# The Glass Minnow Spring

Build a miniature spring-brook aquarium as a slice of real meadow with the water surface open to the sky. A shoal of minnows holds position above a patch of sand that seems to boil.

## The miniature

Make a photorealistic real-time Three.js mini-world diorama. Give the bounded landscape a connected top, volumetric sides and a finished back. Compose it to fill roughly three quarters of the opening view. Use one daylight sun, soft sky fill and contact shadows consistent with terrain and structures. Make a chalk springhead, a waterlogged alder root, a low plank seat and a patch of water crowfoot. Expose a clear side section so the grains in the upwelling and fish above can be seen together.

## Daylight and materials

Use high soft daylight with a few small cloud shadows. Moving caustics follow the pebbles and the fish flanks flash only when they turn. Keep the sandy plume translucent so individual grains remain visible.

## Environmental motion

- Push water up from a bounded patch of sandy bed. It lifts fine grains that fall back around the vent, while larger gravel stays down. Let the downstream current shear the upper plume into a low trail.
- Minnows hold in slower water and dart across the edge of the plume with tail strokes aligned to travel. Water crowfoot leans downstream. Grass above the spring bends in a crosswind, giving a second distinct flow direction.

## Cinematic camera

Start on the exposed side where upwelling grains stand out from the dark alder root. In the rear view the seat, springhead and flowering water plants should make a complete meadow vignette.

Start with **Cinematic** on. Move the camera through a continuous **360° orbit** around a fixed point at the visual centre of the diorama, one full revolution about every 90 seconds. Use an elevated orthographic three-quarter view, stable radius, level horizon and constant angular speed through the loop seam. Keep the entire miniature framed with a little sky or breathing room on every bearing. Keep terrain, sunlight, weather and simulation in world coordinates.

Show a labelled **Cinematic** toggle. Dragging takes over with damped manual orbit. Wheel or pinch zooms within bounds. Re-enabling Cinematic eases back onto the circle from the current bearing. **Reset View** restores the opening composition. Camera controls must preserve the current physical state.

## Physics check

Add “Reduce spring pressure”. First the coarse grains drop, then the fine grains settle. Surface current carries the remaining suspended grains away from the vent.

## Build and output

Deliver one self-contained HTML file that opens locally and works offline. Inline the actual Three.js runtime, scene code, shaders, UI and styles. Generate every mesh, texture, sky, reflection environment and particle in code. Use no external assets, runtime downloads, companion files or build step for the viewer.

Use a fixed seed for placement and repeatable forcing. Advance physics independently of render rate. Instance fine vegetation, reuse particles and cap pixel ratio. Start with the scene alive and demonstrate its main event automatically. Allow the viewer to repeat the physics check. If browser testing is available, inspect the event from both sides and run Cinematic through a complete revolution and a manual takeover. Return only the finished HTML.