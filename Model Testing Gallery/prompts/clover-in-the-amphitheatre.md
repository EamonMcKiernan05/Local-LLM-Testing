# Clover in the Amphitheatre

Create a tiny Roman hillside theatre reclaimed by clover, with one wedge of reconstructed linen awning still spreading shade over the stone benches.

## The miniature

Make a photorealistic real-time Three.js mini-world diorama. Give the bounded landscape a connected top, volumetric sides and a finished back. Compose it to fill roughly three quarters of the opening view. Use one daylight sun, soft sky fill and contact shadows consistent with terrain and structures. Build a complete semicircle of weathered seating and a grassed stage. Include mast sockets, two service stairs and a little pulley station. Each row follows the slope, and a few fallen stones interrupt the perfect arcs.

## Daylight and materials

Render it in hard summer daylight with soft sky fill. The awning should transmit warm light into deep folds and soften the shadow on the clover where its hem sits farther from the ground.

## Environmental motion

- Use an anchored cloth mesh for the awning sector. Wind from the open stage first fills its belly, then runs an undulation along the fabric towards the rim. Tensioned ropes and reinforced seams restrict its shape.
- Tall clover at the unroofed ends bends in the same gust. Stems under the stone seats stay more upright. The shadow boundary should move across real seat risers as the sail changes profile.

## Cinematic camera

Open from outside the broken stage wall. The tilted bowl, little pulley station and open slice of sky should still form a strong silhouette as the camera rounds the back.

Start with **Cinematic** on. Move the camera through a continuous **360° orbit** around a fixed point at the visual centre of the diorama, one full revolution about every 90 seconds. Use an elevated orthographic three-quarter view, stable radius, level horizon and constant angular speed through the loop seam. Keep the entire miniature framed with a little sky or breathing room on every bearing. Keep terrain, sunlight, weather and simulation in world coordinates.

Show a labelled **Cinematic** toggle. Dragging takes over with damped manual orbit. Wheel or pinch zooms within bounds. Re-enabling Cinematic eases back onto the circle from the current bearing. **Reset View** restores the opening composition. Camera controls must preserve the current physical state.

## Physics check

Add “Slack leeward rope”. The corner should drop, the cloth’s lowest point should shift and the shadow should climb a different stone riser before settling.

## Build and output

Deliver one self-contained HTML file that opens locally and works offline. Inline the actual Three.js runtime, scene code, shaders, UI and styles. Generate every mesh, texture, sky, reflection environment and particle in code. Use no external assets, runtime downloads, companion files or build step for the viewer.

Use a fixed seed for placement and repeatable forcing. Advance physics independently of render rate. Instance fine vegetation, reuse particles and cap pixel ratio. Start with the scene alive and demonstrate its main event automatically. Allow the viewer to repeat the physics check. If browser testing is available, inspect the event from both sides and run Cinematic through a complete revolution and a manual takeover. Return only the finished HTML.

DO NOT TOUCH OR LOOK AT ANY FILES OUTSIDE THIS WORKSPACE OR IN ANY OTHER DSH WORKSPACES. DO NOT READ OR COPY CODE FROM ANY OTHER WORKSPACES.