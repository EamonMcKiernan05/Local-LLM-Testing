# Hail at the Sunflower Bowl

Create a bowl of terraced sunflowers with a potting shed and a solitary summer hail shaft passing through sunshine. A white stripe of hailstones briefly traces the slope all the way down to a grassy ditch.

## The miniature

Make a photorealistic real-time Three.js mini-world diorama. Give the bounded landscape a connected top, volumetric sides and a finished back. Compose it to fill roughly three quarters of the opening view. Use one daylight sun, soft sky fill and contact shadows consistent with terrain and structures. Shape one side into high sunny rows and another into a sheltered hollow. Put a zinc roof on the shed, a rain barrel at its corner and a scarecrow whose straw hands clear the plants.

## Daylight and materials

Choose a sunlit afternoon immediately after a warm spell. White hail is distinct from the yellow flower rays. Let a grey cloud shade just the upper rows while the lower bank stays in direct sun.

## Environmental motion

- Launch hailstones from a travelling patch aloft. Bounce them sharply from zinc, damp them on wet soil and deflect them from broad leaves. Stones roll down roof channels and collect above the ditch grass.
- A sunflower head struck hard should nod and recover with stem damping. Clustered hail melts faster on warm bare soil than in the shaded ditch. Route the resulting small trickles downhill without flooding dry upper rows.

## Cinematic camera

Start across the grassy ditch with the roof and the cloud shaft in the same frame. Continue the orbit past the open side of the shed to reveal the sheltered strip of dry ground.

Start with **Cinematic** on. Move the camera through a continuous **360° orbit** around a fixed point at the visual centre of the diorama, one full revolution about every 90 seconds. Use an elevated orthographic three-quarter view, stable radius, level horizon and constant angular speed through the loop seam. Keep the entire miniature framed with a little sky or breathing room on every bearing. Keep terrain, sunlight, weather and simulation in world coordinates.

Show a labelled **Cinematic** toggle. Dragging takes over with damped manual orbit. Wheel or pinch zooms within bounds. Re-enabling Cinematic eases back onto the circle from the current bearing. **Reset View** restores the opening composition. Camera controls must preserve the current physical state.

## Physics check

Add “Repeat hail pass”. The roof should rattle before the stones dropped from its eaves land in the barrel. Check that a leaf shields the soil directly beneath it from some impacts.

## Build and output

Deliver one self-contained HTML file that opens locally and works offline. Inline the actual Three.js runtime, scene code, shaders, UI and styles. Generate every mesh, texture, sky, reflection environment and particle in code. Use no external assets, runtime downloads, companion files or build step for the viewer.

Use a fixed seed for placement and repeatable forcing. Advance physics independently of render rate. Instance fine vegetation, reuse particles and cap pixel ratio. Start with the scene alive and demonstrate its main event automatically. Allow the viewer to repeat the physics check. If browser testing is available, inspect the event from both sides and run Cinematic through a complete revolution and a manual takeover. Return only the finished HTML.