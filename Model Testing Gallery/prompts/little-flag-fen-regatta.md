# Little Flag Fen Regatta

Make a flooded lawn behind a thatched village hall the setting for a regatta of folded paper boats. The course passes through standing grass into a little patch of open water.

## The miniature

Make a photorealistic real-time Three.js mini-world diorama. Give the bounded landscape a connected top, volumetric sides and a finished back. Compose it to fill roughly three quarters of the opening view. Use one daylight sun, soft sky fill and contact shadows consistent with terrain and structures. Build a grandstand from two fruit crates, bright wool pennants and a real cutaway from dry humus into saturated clay. Give each folded boat distinct creases, thickness and a different waterline as it becomes wet.

## Daylight and materials

Choose a warm morning with one drifting cloud and bright natural reflections. Paper just above the waterline should darken by slow capillary wetting. Dry folds retain fine paper fibres and crisp shadows.

## Environmental motion

- Drive the boats with wind and surface drag. Exposed folds catch different amounts of wind. Passage through standing grass slows and turns a boat only when its hull contacts a stem.
- As wetting climbs a crease, let one intentionally leaky craft list slightly and lose freeboard. Short waves wash onto its low side sooner. Other boats remain steady in the same patch of water.

## Cinematic camera

Open at the crate grandstand looking over a little flotilla, with the thatched roof anchoring the horizon. Carry the camera around the course independently of any boat.

Start with **Cinematic** on. Move the camera through a continuous **360° orbit** around a fixed point at the visual centre of the diorama, one full revolution about every 90 seconds. Use an elevated orthographic three-quarter view, stable radius, level horizon and constant angular speed through the loop seam. Keep the entire miniature framed with a little sky or breathing room on every bearing. Keep terrain, sunlight, weather and simulation in world coordinates.

Show a labelled **Cinematic** toggle. Dragging takes over with damped manual orbit. Wheel or pinch zooms within bounds. Re-enabling Cinematic eases back onto the circle from the current bearing. **Reset View** restores the opening composition. Camera controls must preserve the current physical state.

## Physics check

Add “Launch a dry twin”. Give it the same folds and mass before wetting. As both pass a pennant, their changing waterlines and response to a gust should reveal which hull has absorbed more water.

## Build and output

Deliver one self-contained HTML file that opens locally and works offline. Inline the actual Three.js runtime, scene code, shaders, UI and styles. Generate every mesh, texture, sky, reflection environment and particle in code. Use no external assets, runtime downloads, companion files or build step for the viewer.

Use a fixed seed for placement and repeatable forcing. Advance physics independently of render rate. Instance fine vegetation, reuse particles and cap pixel ratio. Start with the scene alive and demonstrate its main event automatically. Allow the viewer to repeat the physics check. If browser testing is available, inspect the event from both sides and run Cinematic through a complete revolution and a manual takeover. Return only the finished HTML.