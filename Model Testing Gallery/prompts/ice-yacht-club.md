# The Ice Yacht Club

Create a tiny sailing club on a still-frozen lake, with a single lateen-rigged ice yacht rounding three marker flags while exposed grass on the shore already looks like spring.

## The miniature

Make a photorealistic real-time Three.js mini-world diorama. Give the bounded landscape a connected top, volumetric sides and a finished back. Compose it to fill roughly three quarters of the opening view. Use one daylight sun, soft sky fill and contact shadows consistent with terrain and structures. Cut the lake as an oval jewel of dark ice in a turf rim. Include a low red clubhouse, a slipway on the shore and old runner scratches. Mark the sailing circuit on intact ice away from a small open-water patch at the outlet.

## Daylight and materials

Use a clear bright March afternoon. Give polished runner tracks sharp streaks that fade over rough frost. Let clouds and the sail appear in different proportions across matte and glossy patches.

## Environmental motion

- Model side force from apparent wind and a strong lateral grip on the runners. The yacht accelerates on a reach, trims its sail through a turn and coasts through a short lull. Route the three runners over the same hull transform.
- Coherent gusts ripple the open outlet, tilt the flags in sequence and lean the tall shore grass before reaching the sail. Allow slight sideways slip only in a hard turn and draw corresponding curved scratches.

## Cinematic camera

Begin above the clubhouse so the open water and working yacht occupy opposite sides of the little lake. Give the island’s reverse side visible shoreline roots and a neatly stored second mast.

Start with **Cinematic** on. Move the camera through a continuous **360° orbit** around a fixed point at the visual centre of the diorama, one full revolution about every 90 seconds. Use an elevated orthographic three-quarter view, stable radius, level horizon and constant angular speed through the loop seam. Keep the entire miniature framed with a little sky or breathing room on every bearing. Keep terrain, sunlight, weather and simulation in world coordinates.

Show a labelled **Cinematic** toggle. Dragging takes over with damped manual orbit. Wheel or pinch zooms within bounds. Re-enabling Cinematic eases back onto the circle from the current bearing. **Reset View** restores the opening composition. Camera controls must preserve the current physical state.

## Physics check

Add “Ease sheet”. Sail camber and drive should change before vehicle speed falls. Fresh tracks continue forward under momentum even after the sail begins to flutter.

## Build and output

Deliver one self-contained HTML file that opens locally and works offline. Inline the actual Three.js runtime, scene code, shaders, UI and styles. Generate every mesh, texture, sky, reflection environment and particle in code. Use no external assets, runtime downloads, companion files or build step for the viewer.

Use a fixed seed for placement and repeatable forcing. Advance physics independently of render rate. Instance fine vegetation, reuse particles and cap pixel ratio. Start with the scene alive and demonstrate its main event automatically. Allow the viewer to repeat the physics check. If browser testing is available, inspect the event from both sides and run Cinematic through a complete revolution and a manual takeover. Return only the finished HTML.