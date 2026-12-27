# The Beach under the Glacier

Create a crescent beach beside a little tidewater glacier, with a grounded blue iceberg at one end. A small calving slab sends a single wave across quiet water towards a strip of dune grass.

## The miniature

Make a photorealistic real-time Three.js mini-world diorama. Give the bounded landscape a connected top, volumetric sides and a finished back. Compose it to fill roughly three quarters of the opening view. Use one daylight sun, soft sky fill and contact shadows consistent with terrain and structures. Make a fractured ice front, a shallow sill visible in the cutaway water and a near beach with a stranded timber beam. Place a tiny unmanned survey hut well uphill among dwarf willow. Give the front of the slab a recognisable dark sediment stripe.

## Daylight and materials

Light it on a clear polar summer morning. Blue cracks remain dark, the stripe is visible through a thin ice edge and the smooth sea holds a stable reflection before the event.

## Environmental motion

- Release the slab at an existing fracture, let it fall, displace water, roll towards a stable floating attitude and leave its old face exposed. Generate the wave at impact and allow it to cross the bay at a readable speed.
- As the wave shoals, its front steepens and runs partway up the beach. The timber can shift only once water reaches it. Give the grounded berg a much smaller movement than the freely floating slab.

## Cinematic camera

Open diagonally across the bay with glacier and beach both in frame. From the far side of the orbit, show the fresh fracture matching the sediment stripe of the new iceberg.

Start with **Cinematic** on. Move the camera through a continuous **360° orbit** around a fixed point at the visual centre of the diorama, one full revolution about every 90 seconds. Use an elevated orthographic three-quarter view, stable radius, level horizon and constant angular speed through the loop seam. Keep the entire miniature framed with a little sky or breathing room on every bearing. Keep terrain, sunlight, weather and simulation in world coordinates.

Show a labelled **Cinematic** toggle. Dragging takes over with damped manual orbit. Wheel or pinch zooms within bounds. Re-enabling Cinematic eases back onto the circle from the current bearing. **Reset View** restores the opening composition. Camera controls must preserve the current physical state.

## Physics check

Add “Replay calving”. At impact the beach should still be dry. Pause when the wave reaches the timber to see the changed ice face and a continuous wet run-up line.

## Build and output

Deliver one self-contained HTML file that opens locally and works offline. Inline the actual Three.js runtime, scene code, shaders, UI and styles. Generate every mesh, texture, sky, reflection environment and particle in code. Use no external assets, runtime downloads, companion files or build step for the viewer.

Use a fixed seed for placement and repeatable forcing. Advance physics independently of render rate. Instance fine vegetation, reuse particles and cap pixel ratio. Start with the scene alive and demonstrate its main event automatically. Allow the viewer to repeat the physics check. If browser testing is available, inspect the event from both sides and run Cinematic through a complete revolution and a manual takeover. Return only the finished HTML.

DO NOT TOUCH OR LOOK AT ANY FILES OUTSIDE THIS WORKSPACE OR IN ANY OTHER DSH WORKSPACES. DO NOT READ OR COPY CODE FROM ANY OTHER WORKSPACES.