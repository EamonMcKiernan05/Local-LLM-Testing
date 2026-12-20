# Ochre Potter’s Bank

Create a thumbnail valley where a clay digger’s barrow rests above a yellow streambank. A short shower upstream sends a ribbon of ochre through an otherwise clear creek.

## The miniature

Make a photorealistic real-time Three.js mini-world diorama. Give the bounded landscape a connected top, volumetric sides and a finished back. Compose it to fill roughly three quarters of the opening view. Use one daylight sun, soft sky fill and contact shadows consistent with terrain and structures. Expose red topsoil, a mustard clay seam and grey gravel in a cut bank. Put a timber digging shelter on a level grass shelf and wet wheel ruts down to a shallow ford. Leave one boot print holding clear water.

## Daylight and materials

Use warm sun after a shower, with the main cloud retreating up-valley. Show glossy clay in ruts, coarse rough gravel at the toe and tiny sharp glints on water crossing the ford.

## Environmental motion

- Introduce runoff at the upper rut. It gathers sediment only where it touches the clay seam. At the creek the coloured plume narrows, bends downstream and thins at its edges as it mixes.
- Let coarser grains settle on the inside of the bend while the finest colour travels farther. Grass at the rut edge moves in current at its base and dries first at the tips. The high boot print stays clear.

## Cinematic camera

Start at the downstream end looking along the ochre plume towards the barrow. Arc far enough for the cross section and the untouched boot print to separate in depth.

Start with **Cinematic** on. Move the camera through a continuous **360° orbit** around a fixed point at the visual centre of the diorama, one full revolution about every 90 seconds. Use an elevated orthographic three-quarter view, stable radius, level horizon and constant angular speed through the loop seam. Keep the entire miniature framed with a little sky or breathing room on every bearing. Keep terrain, sunlight, weather and simulation in world coordinates.

Show a labelled **Cinematic** toggle. Dragging takes over with damped manual orbit. Wheel or pinch zooms within bounds. Re-enabling Cinematic eases back onto the circle from the current bearing. **Reset View** restores the opening composition. Camera controls must preserve the current physical state.

## Physics check

Add “Rinse the rut” to send one clear head of water. The colour should appear first below the exposed clay and only later in the creek, leaving a small real deposit near the confluence.

## Build and output

Deliver one self-contained HTML file that opens locally and works offline. Inline the actual Three.js runtime, scene code, shaders, UI and styles. Generate every mesh, texture, sky, reflection environment and particle in code. Use no external assets, runtime downloads, companion files or build step for the viewer.

Use a fixed seed for placement and repeatable forcing. Advance physics independently of render rate. Instance fine vegetation, reuse particles and cap pixel ratio. Start with the scene alive and demonstrate its main event automatically. Allow the viewer to repeat the physics check. If browser testing is available, inspect the event from both sides and run Cinematic through a complete revolution and a manual takeover. Return only the finished HTML.