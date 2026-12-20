# The Cranberry Corral

Build a little flooded cranberry farm like a red patchwork quilt. A floating yellow boom slowly sweeps a dense red carpet of cranberries into a corner beside a wooden loading stage.

## The miniature

Make a photorealistic real-time Three.js mini-world diorama. Give the bounded landscape a connected top, volumetric sides and a finished back. Compose it to fill roughly three quarters of the opening view. Use one daylight sun, soft sky fill and contact shadows consistent with terrain and structures. Shape two bounded rectangular growing beds with a diagonal ditch, a grassy berm and a cream harvesting shed. Show the low vines below the water and a few baskets full of berries already raised onto the stage.

## Daylight and materials

Choose warm autumn afternoon light. Give red berry skins small sharp highlights, muted wine-red shadows and enough colour variation to show individual fruit. Sky should reflect through the dark channels opening between rafts.

## Environmental motion

- Float berries at closely spaced heights with packing and collision approximations. A slow sweep of the hinged boom gathers them on its leading side, building a thicker layer there and leaving open water in its wake.
- Wind presses loose fruit into the downwind corner. A small boat wake carries through the packing as a rolling lift, strongest in open channels. Wet grass on the berm moves in the same wind as the loose berries.

## Cinematic camera

Frame the opening over the loading stage with the yellow boom cutting the red bed diagonally. Use the reverse view to expose pale vine stems under the area it has cleared.

Start with **Cinematic** on. Move the camera through a continuous **360° orbit** around a fixed point at the visual centre of the diorama, one full revolution about every 90 seconds. Use an elevated orthographic three-quarter view, stable radius, level horizon and constant angular speed through the loop seam. Keep the entire miniature framed with a little sky or breathing room on every bearing. Keep terrain, sunlight, weather and simulation in world coordinates.

Show a labelled **Cinematic** toggle. Dragging takes over with damped manual orbit. Wheel or pinch zooms within bounds. Re-enabling Cinematic eases back onto the circle from the current bearing. **Reset View** restores the opening composition. Camera controls must preserve the current physical state.

## Physics check

Add “Open boom gate”. A narrow stream of berries escapes and fans out into open water. The packing should relax from the opening backwards rather than thinning everywhere at once.

## Build and output

Deliver one self-contained HTML file that opens locally and works offline. Inline the actual Three.js runtime, scene code, shaders, UI and styles. Generate every mesh, texture, sky, reflection environment and particle in code. Use no external assets, runtime downloads, companion files or build step for the viewer.

Use a fixed seed for placement and repeatable forcing. Advance physics independently of render rate. Instance fine vegetation, reuse particles and cap pixel ratio. Start with the scene alive and demonstrate its main event automatically. Allow the viewer to repeat the physics check. If browser testing is available, inspect the event from both sides and run Cinematic through a complete revolution and a manual takeover. Return only the finished HTML.