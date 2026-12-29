# The Lavender Skep Yard

Make a circular dry-stone bee yard on a lavender hillside. Three straw skeps sit in wall niches, and returning bees have to find moving flower heads in a gusty strip of grass.

## The miniature

Make a photorealistic real-time Three.js mini-world diorama. Give the bounded landscape a connected top, volumetric sides and a finished back. Compose it to fill roughly three quarters of the opening view. Use one daylight sun, soft sky fill and contact shadows consistent with terrain and structures. Build the little enclosure from uneven warm stone with a gap facing the sun. Add a lavender drying rack, a dented watering can and a shallow dish with pebbles above the water. Give the skeps carefully wound straw courses.

## Daylight and materials

Use clear late-afternoon light under one high cloud. Lavender should show dusky violet at the base and fine silver hairs at the tips. Leave the inner wall in cooler shade, with reflected light on the skep entrances.

## Environmental motion

- Make flowering stems flex with a wind field modified by the wall and gap. Give the flower heads inertia. Flying bees can compensate against a steady breeze, but must correct their approach when a transient gust shifts the landing flower.
- Attach landed bees to the actual blossom transform. In the water dish, cast tiny rings where individuals touch down at the pebble edge. Keep flight paths bounded to a few legible routes rather than uniform noise.

## Cinematic camera

Open above the gap with rows of lavender leading to the three niches. Build the wall thick enough for the reverse view to reveal a distinct sheltered pocket behind it.

Start with **Cinematic** on. Move the camera through a continuous **360° orbit** around a fixed point at the visual centre of the diorama, one full revolution about every 90 seconds. Use an elevated orthographic three-quarter view, stable radius, level horizon and constant angular speed through the loop seam. Keep the entire miniature framed with a little sky or breathing room on every bearing. Keep terrain, sunlight, weather and simulation in world coordinates.

Show a labelled **Cinematic** toggle. Dragging takes over with damped manual orbit. Wheel or pinch zooms within bounds. Re-enabling Cinematic eases back onto the circle from the current bearing. **Reset View** restores the opening composition. Camera controls must preserve the current physical state.

## Physics check

Add “Crosswind through gate”. Near-gate flowers should swing farther, and a returning bee should briefly overshoot, correct and land. Bees in the lee keep shorter, more direct approaches.

## Build and output

Deliver one self-contained HTML file that opens locally and works offline. Inline the actual Three.js runtime, scene code, shaders, UI and styles. Generate every mesh, texture, sky, reflection environment and particle in code. Use no external assets, runtime downloads, companion files or build step for the viewer.

Use a fixed seed for placement and repeatable forcing. Advance physics independently of render rate. Instance fine vegetation, reuse particles and cap pixel ratio. Start with the scene alive and demonstrate its main event automatically. Allow the viewer to repeat the physics check. If browser testing is available, inspect the event from both sides and run Cinematic through a complete revolution and a manual takeover. Return only the finished HTML.

DO NOT TOUCH OR LOOK AT ANY FILES OUTSIDE THIS WORKSPACE OR IN ANY OTHER DSH WORKSPACES. DO NOT READ OR COPY CODE FROM ANY OTHER WORKSPACES.