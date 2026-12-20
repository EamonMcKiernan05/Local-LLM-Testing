# The Barge Horse’s Towpath

Build a miniature grassy canal bend around a rope-worn stone pillar. A single horse on the towpath pulls a narrow market barge round the bend, and the towline gradually wraps onto the pillar.

## The miniature

Make a photorealistic real-time Three.js mini-world diorama. Give the bounded landscape a connected top, volumetric sides and a finished back. Compose it to fill roughly three quarters of the opening view. Use one daylight sun, soft sky fill and contact shadows consistent with terrain and structures. Give the barge a low cargo deck, tied produce hampers and a stern rudder. Put white paint on the worn part of the stone, water lilies on the inside bank and a few hoof marks in the soft towpath.

## Daylight and materials

Use bright low morning sun. The live rope should cast a fine shadow across the grass before it reaches the pillar. Water is brown-green over mud and silvery where it reflects sky near the stern.

## Environmental motion

- Maintain a finite towline length between harness and boat. As the horse rounds the bend, solve the contact path around the pillar and apply tension along the correct final segment at the bow.
- Let the barge’s mass delay its turn. Its outer-bank wake bends lilies before the stern passes them. Hooves press grass, and slack line may touch water briefly when the horse slows.

## Cinematic camera

Frame the curve with the pillar between horse and boat and enough separation to see both ends of the towline. A reverse bearing should expose the actual groove in the stone.

Start with **Cinematic** on. Move the camera through a continuous **360° orbit** around a fixed point at the visual centre of the diorama, one full revolution about every 90 seconds. Use an elevated orthographic three-quarter view, stable radius, level horizon and constant angular speed through the loop seam. Keep the entire miniature framed with a little sky or breathing room on every bearing. Keep terrain, sunlight, weather and simulation in world coordinates.

Show a labelled **Cinematic** toggle. Dragging takes over with damped manual orbit. Wheel or pinch zooms within bounds. Re-enabling Cinematic eases back onto the circle from the current bearing. **Reset View** restores the opening composition. Camera controls must preserve the current physical state.

## Physics check

Add “Halt horse”. The barge coasts, takes tension off the line and leaves a wake travelling behind it. Resume from the existing geometry so the rope tightens before the boat accelerates.

## Build and output

Deliver one self-contained HTML file that opens locally and works offline. Inline the actual Three.js runtime, scene code, shaders, UI and styles. Generate every mesh, texture, sky, reflection environment and particle in code. Use no external assets, runtime downloads, companion files or build step for the viewer.

Use a fixed seed for placement and repeatable forcing. Advance physics independently of render rate. Instance fine vegetation, reuse particles and cap pixel ratio. Start with the scene alive and demonstrate its main event automatically. Allow the viewer to repeat the physics check. If browser testing is available, inspect the event from both sides and run Cinematic through a complete revolution and a manual takeover. Return only the finished HTML.