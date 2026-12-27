# The Chestnut and the Switchbacks

Build a steep miniature chestnut orchard with a zigzag mule path. A burst seed case drops its chestnuts onto the upper turn, sending them on different journeys through grass, grit and a shallow rill.

## The miniature

Make a photorealistic real-time Three.js mini-world diorama. Give the bounded landscape a connected top, volumetric sides and a finished back. Compose it to fill roughly three quarters of the opening view. Use one daylight sun, soft sky fill and contact shadows consistent with terrain and structures. Put a little stone gathering house on the lower bend and one empty basket against its wall. Show roots, chestnut husks and worn stone steps in the exposed side. Make one nut fall on grass and another strike the hard path.

## Daylight and materials

Use crisp autumn daylight, warm enough to reveal the reddish gloss of a fresh chestnut yet neutral on the white inner husk. Moving cloud shade must cross both orchard floor and house.

## Environmental motion

- Simulate rolling and impact using the actual terrain normal, local roughness and slightly asymmetric nut shapes. Grass catches a low-energy chestnut while the hard path sends another round a switchback.
- A nut entering the rill makes one small splash and settles on gravel when its momentum is spent. The branch releases its stored bend after the case drops. Keep grass tips moving around the resting nuts.

## Cinematic camera

Open above the lower bend with the collecting basket visible and both descent routes rising behind it. The far side of the circuit should show the change in height between adjacent paths.

Start with **Cinematic** on. Move the camera through a continuous **360° orbit** around a fixed point at the visual centre of the diorama, one full revolution about every 90 seconds. Use an elevated orthographic three-quarter view, stable radius, level horizon and constant angular speed through the loop seam. Keep the entire miniature framed with a little sky or breathing room on every bearing. Keep terrain, sunlight, weather and simulation in world coordinates.

Show a labelled **Cinematic** toggle. Dragging takes over with damped manual orbit. Wheel or pinch zooms within bounds. Re-enabling Cinematic eases back onto the circle from the current bearing. **Reset View** restores the opening composition. Camera controls must preserve the current physical state.

## Physics check

Add “Drop the pair again”. Use identical starting conditions so viewers can inspect the two routes from different camera angles. The grass-caught nut should never emerge below its resting place.

## Build and output

Deliver one self-contained HTML file that opens locally and works offline. Inline the actual Three.js runtime, scene code, shaders, UI and styles. Generate every mesh, texture, sky, reflection environment and particle in code. Use no external assets, runtime downloads, companion files or build step for the viewer.

Use a fixed seed for placement and repeatable forcing. Advance physics independently of render rate. Instance fine vegetation, reuse particles and cap pixel ratio. Start with the scene alive and demonstrate its main event automatically. Allow the viewer to repeat the physics check. If browser testing is available, inspect the event from both sides and run Cinematic through a complete revolution and a manual takeover. Return only the finished HTML.

DO NOT TOUCH OR LOOK AT ANY FILES OUTSIDE THIS WORKSPACE OR IN ANY OTHER DSH WORKSPACES. DO NOT READ OR COPY CODE FROM ANY OTHER WORKSPACES.