# Rain Bells of the Hill School

Make a grass-covered island containing a one-room Japanese hillside school, three rain chains and three catching basins. Each chain is a different physical route from the same tiled roof to the earth.

## The miniature

Make a photorealistic real-time Three.js mini-world diorama. Give the bounded landscape a connected top, volumetric sides and a finished back. Compose it to fill roughly three quarters of the opening view. Use one daylight sun, soft sky fill and contact shadows consistent with terrain and structures. Give the roof a broad eave, a short veranda and a tiny pair of wellingtons at the door. Build one cup chain, one link chain and one downspout ending above a stone trough. A little rill joins their outlets below the garden.

## Daylight and materials

Use warm sun through a brief rain curtain on one side of the hill. Reflect the school windows in smooth water between impacts and show the last drops sparkling against the dark eave.

## Environmental motion

- Distribute captured roof water by gutter slope. Let the cup chain fill and overflow in a delayed rhythm, the plain links carry a continuous film until flow grows, and the downspout discharge as a concentrated jet.
- Each basin receives rings or turbulence at the point where its own stream lands. Meanwhile the small meadow behind the school bends under episodic raindrop impacts and a steady crosswind.

## Cinematic camera

Frame the opening at the veranda corner with all three chains distinct against the timber. Give the reverse side a complete schoolyard, chalk hopscotch and the start of the shared roof.

Start with **Cinematic** on. Move the camera through a continuous **360° orbit** around a fixed point at the visual centre of the diorama, one full revolution about every 90 seconds. Use an elevated orthographic three-quarter view, stable radius, level horizon and constant angular speed through the loop seam. Keep the entire miniature framed with a little sky or breathing room on every bearing. Keep terrain, sunlight, weather and simulation in world coordinates.

Show a labelled **Cinematic** toggle. Dragging takes over with damped manual orbit. Wheel or pinch zooms within bounds. Re-enabling Cinematic eases back onto the circle from the current bearing. **Reset View** restores the opening composition. Camera controls must preserve the current physical state.

## Physics check

Add “Stop shower”. The plain links thin, the cups finish emptying and the basins keep rippling on their own. None of these should turn off on the same frame.

## Build and output

Deliver one self-contained HTML file that opens locally and works offline. Inline the actual Three.js runtime, scene code, shaders, UI and styles. Generate every mesh, texture, sky, reflection environment and particle in code. Use no external assets, runtime downloads, companion files or build step for the viewer.

Use a fixed seed for placement and repeatable forcing. Advance physics independently of render rate. Instance fine vegetation, reuse particles and cap pixel ratio. Start with the scene alive and demonstrate its main event automatically. Allow the viewer to repeat the physics check. If browser testing is available, inspect the event from both sides and run Cinematic through a complete revolution and a manual takeover. Return only the finished HTML.

DO NOT TOUCH OR LOOK AT ANY FILES OUTSIDE THIS WORKSPACE OR IN ANY OTHER DSH WORKSPACES. DO NOT READ OR COPY CODE FROM ANY OTHER WORKSPACES.