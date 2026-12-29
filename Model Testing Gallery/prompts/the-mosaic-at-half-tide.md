# The Mosaic at Half Tide

Make the floor of a Roman seaside villa the centre of a small coastal diorama. Half the mosaic lies below clear tidal water. At the right height, a dolphin pattern becomes continuous across the wet line.

## The miniature

Make a photorealistic real-time Three.js mini-world diorama. Give the bounded landscape a connected top, volumetric sides and a finished back. Compose it to fill roughly three quarters of the opening view. Use one daylight sun, soft sky fill and contact shadows consistent with terrain and structures. Build two surviving columns, an orange-red tessellated border, a grassy collapsed wall and a stone drainage slit to the sea. Separate tesserae near the eroded edge to reveal the mortar bed. Leave a little family of limpets on the drowned doorway.

## Daylight and materials

Set clear late-morning sun across the floor at an oblique angle. Dry tesserae are dusty and pale, wet ones darker and saturated. Submerged detail should shift with refraction while the stone itself stays fixed.

## Environmental motion

- Push shallow swash into the villa through the doorway and slit. Let the returning sheet drain around raised mortar ridges into a side sump. Do not flood points equally just because they share a global height.
- As ripples calm, refraction weakens and the dolphin becomes legible again. Blades of grass trail only where the swash reaches the wall. A single shell rotates in the sump before settling.

## Cinematic camera

Open looking over the damaged wall along the dolphin’s curved back. From the seaward side the arches of the two columns and the grassy mound should frame the same piece of floor.

Start with **Cinematic** on. Move the camera through a continuous **360° orbit** around a fixed point at the visual centre of the diorama, one full revolution about every 90 seconds. Use an elevated orthographic three-quarter view, stable radius, level horizon and constant angular speed through the loop seam. Keep the entire miniature framed with a little sky or breathing room on every bearing. Keep terrain, sunlight, weather and simulation in world coordinates.

Show a labelled **Cinematic** toggle. Dragging takes over with damped manual orbit. Wheel or pinch zooms within bounds. Re-enabling Cinematic eases back onto the circle from the current bearing. **Reset View** restores the opening composition. Camera controls must preserve the current physical state.

## Physics check

Add “Hold mean tide”. Longshore waves still send thin individual tongues over the mosaic. Distortion must remain confined to the pixels covered by actual moving water.

## Build and output

Deliver one self-contained HTML file that opens locally and works offline. Inline the actual Three.js runtime, scene code, shaders, UI and styles. Generate every mesh, texture, sky, reflection environment and particle in code. Use no external assets, runtime downloads, companion files or build step for the viewer.

Use a fixed seed for placement and repeatable forcing. Advance physics independently of render rate. Instance fine vegetation, reuse particles and cap pixel ratio. Start with the scene alive and demonstrate its main event automatically. Allow the viewer to repeat the physics check. If browser testing is available, inspect the event from both sides and run Cinematic through a complete revolution and a manual takeover. Return only the finished HTML.

DO NOT TOUCH OR LOOK AT ANY FILES OUTSIDE THIS WORKSPACE OR IN ANY OTHER DSH WORKSPACES. DO NOT READ OR COPY CODE FROM ANY OTHER WORKSPACES.