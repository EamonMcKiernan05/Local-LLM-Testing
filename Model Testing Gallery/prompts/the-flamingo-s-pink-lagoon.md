# 074 — The Flamingo’s Pink Lagoon

Build a shallow soda-lake island with a necklace of cone-shaped mud nests and a feeding flock. Their slowly moving feet stir soft grey fans through a mirror-pink lagoon.

## The miniature

Make a photorealistic real-time Three.js mini-world diorama. Give the bounded landscape a connected top, volumetric sides and a finished back. Compose it to fill roughly three quarters of the opening view. Use one daylight sun, soft sky fill and contact shadows consistent with terrain and structures. Put a tiny reed survey blind on the high bank and clumps of short salt grass above the nesting flat. Build the flamingos with recognisable reversed-looking ankle joints, curved necks and broad webbed feet. Vary pose and stance leg.

## Daylight and materials

Use a clear tropical morning with a slight warm haze near the horizon. Let the pink come from reflected plumage and subtle water tint. White sunlit feathers retain their detail, and the dark nests read against pale water.

## Environmental motion

- Give stirring feet real contact with the bed. Each stroke lifts a local cloud of fines while water displacement creates a much faster spreading ring. The weak cross-current carries sediment down-lagoon and coarse particles settle first.
- When a bird lifts one leg to rest, stop making marks on that side. Keep beaks near the water while feeding. Small grass patches and the blind’s loose reed ends register the breeze driving windlets across the far shore.

## Cinematic camera

Open from the nesting flat with the long-legged reflections visible and the feeding trails on the open side. Make the orbit reveal how little water actually covers the bed.

Start with **Cinematic** on. Move the camera through a continuous **360° orbit** around a fixed point at the visual centre of the diorama, one full revolution about every 90 seconds. Use an elevated orthographic three-quarter view, stable radius, level horizon and constant angular speed through the loop seam. Keep the entire miniature framed with a little sky or breathing room on every bearing. Keep terrain, sunlight, weather and simulation in world coordinates.

Show a labelled **Cinematic** toggle. Dragging takes over with damped manual orbit. Wheel or pinch zooms within bounds. Re-enabling Cinematic eases back onto the circle from the current bearing. **Reset View** restores the opening composition. Camera controls must preserve the current physical state.

## Physics check

Add “Calm the current”. Feeding still raises silt, but the clouds stay closer to the birds. The circular surface ripples should still outrun the much slower suspended sediment.

## Build and output

Deliver one self-contained HTML file that opens locally and works offline. Inline the actual Three.js runtime, scene code, shaders, UI and styles. Generate every mesh, texture, sky, reflection environment and particle in code. Use no external assets, runtime downloads, companion files or build step for the viewer.

Use a fixed seed for placement and repeatable forcing. Advance physics independently of render rate. Instance fine vegetation, reuse particles and cap pixel ratio. Start with the scene alive and demonstrate its main event automatically. Allow the viewer to repeat the physics check. If browser testing is available, inspect the event from both sides and run Cinematic through a complete revolution and a manual takeover. Return only the finished HTML.