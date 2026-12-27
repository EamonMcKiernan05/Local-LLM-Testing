# The Ceiba’s Blue Window

Cut a miniature cenote from a round limestone plateau. A huge ceiba leans above a water-filled chamber where the shadow of its living crown is visible through two skylights.

## The miniature

Make a photorealistic real-time Three.js mini-world diorama. Give the bounded landscape a connected top, volumetric sides and a finished back. Compose it to fill roughly three quarters of the opening view. Use one daylight sun, soft sky fill and contact shadows consistent with terrain and structures. Make one hole the full width of a cottage and the other narrow as a well. Wrap buttress roots around both rims, descend a rope ladder from a tiny open shelter and put a pale submerged ledge across the chamber.

## Daylight and materials

Use direct late-morning sun with cool reflected sky under the overhang. Surface grass is warm, wiry and short. Give the two openings distinct sun patches whose positions follow the actual light direction.

## Environmental motion

- Let intermittent wind cross the larger aperture and send a small packet of capillary waves across that patch. The roof shelters the far side. Rippling refraction moves the patch on the ledge without moving the limestone.
- A heavy branch releases collected droplets through the smaller aperture. Each falls its actual distance, disturbs the surface below and adds a second ripple family that crosses the wind waves.

## Cinematic camera

Start where the smaller water ring can be seen through the side cut, with the crown silhouetted above it. Make the reverse side a complete plateau with both rims and the ladder anchor.

Start with **Cinematic** on. Move the camera through a continuous **360° orbit** around a fixed point at the visual centre of the diorama, one full revolution about every 90 seconds. Use an elevated orthographic three-quarter view, stable radius, level horizon and constant angular speed through the loop seam. Keep the entire miniature framed with a little sky or breathing room on every bearing. Keep terrain, sunlight, weather and simulation in world coordinates.

Show a labelled **Cinematic** toggle. Dragging takes over with damped manual orbit. Wheel or pinch zooms within bounds. Re-enabling Cinematic eases back onto the circle from the current bearing. **Reset View** restores the opening composition. Camera controls must preserve the current physical state.

## Physics check

Add “Still the breeze”. Reflected leaf detail becomes sharper as the wind waves fade. The slow drops under the second hole should still draw rings and disturb the sun patch locally.

## Build and output

Deliver one self-contained HTML file that opens locally and works offline. Inline the actual Three.js runtime, scene code, shaders, UI and styles. Generate every mesh, texture, sky, reflection environment and particle in code. Use no external assets, runtime downloads, companion files or build step for the viewer.

Use a fixed seed for placement and repeatable forcing. Advance physics independently of render rate. Instance fine vegetation, reuse particles and cap pixel ratio. Start with the scene alive and demonstrate its main event automatically. Allow the viewer to repeat the physics check. If browser testing is available, inspect the event from both sides and run Cinematic through a complete revolution and a manual takeover. Return only the finished HTML.

DO NOT TOUCH OR LOOK AT ANY FILES OUTSIDE THIS WORKSPACE OR IN ANY OTHER DSH WORKSPACES. DO NOT READ OR COPY CODE FROM ANY OTHER WORKSPACES.