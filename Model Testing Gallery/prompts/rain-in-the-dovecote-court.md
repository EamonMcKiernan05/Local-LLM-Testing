# Rain in the Dovecote Court

Create a little earthen courtyard village during a brief sunshower. Tall perforated dovecotes shed water into a network of hand-cut channels feeding a single mulberry tree.

## The miniature

Make a photorealistic real-time Three.js mini-world diorama. Give the bounded landscape a connected top, volumetric sides and a finished back. Compose it to fill roughly three quarters of the opening view. Use one daylight sun, soft sky fill and contact shadows consistent with terrain and structures. Arrange three tapering mud-brick towers around a grassy court, with nesting holes, projecting twig perches and narrow doors. Put broken pottery at two spouts, a tiled doorstep on the high side and the tree in a low planting basin.

## Daylight and materials

Use a bright afternoon with one local cloud. The sun remains visible to the side, making falling drops flash against the shaded masonry. Distinguish soaked earth from wet glazed pottery by roughness.

## Environmental motion

- Catch rain according to exposed roof area, then run bounded streams from real spouts. One pottery piece splits its falling stream. A thin film crawls along the court channels until it reaches the mulberry basin.
- Let pigeon feet land on individual perches as rain begins. Sheltered grass under the eaves stays upright and pale. Exposed grass bends under collected water and springs as droplets roll off.

## Cinematic camera

Start opposite the court entrance with a clear line between the twin spouts and central tree. Give the outside of each tower its own perches and drainage path for the reverse view.

Start with **Cinematic** on. Move the camera through a continuous **360° orbit** around a fixed point at the visual centre of the diorama, one full revolution about every 90 seconds. Use an elevated orthographic three-quarter view, stable radius, level horizon and constant angular speed through the loop seam. Keep the entire miniature framed with a little sky or breathing room on every bearing. Keep terrain, sunlight, weather and simulation in world coordinates.

Show a labelled **Cinematic** toggle. Dragging takes over with damped manual orbit. Wheel or pinch zooms within bounds. Re-enabling Cinematic eases back onto the circle from the current bearing. **Reset View** restores the opening composition. Camera controls must preserve the current physical state.

## Physics check

Add “Pass the shower”. Daylight returns to the court while stored roof water is still draining. The tree basin should be last to reach its highest level.

## Build and output

Deliver one self-contained HTML file that opens locally and works offline. Inline the actual Three.js runtime, scene code, shaders, UI and styles. Generate every mesh, texture, sky, reflection environment and particle in code. Use no external assets, runtime downloads, companion files or build step for the viewer.

Use a fixed seed for placement and repeatable forcing. Advance physics independently of render rate. Instance fine vegetation, reuse particles and cap pixel ratio. Start with the scene alive and demonstrate its main event automatically. Allow the viewer to repeat the physics check. If browser testing is available, inspect the event from both sides and run Cinematic through a complete revolution and a manual takeover. Return only the finished HTML.