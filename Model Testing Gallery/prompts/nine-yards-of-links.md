# Nine Yards of Links

Build an entire tiny coastal golf hole on a headland shaped like a comma. Show how a crosswind and the grain of real turf affect a single ball travelling from tee to cup.

## The miniature

Make a photorealistic real-time Three.js mini-world diorama. Give the bounded landscape a connected top, volumetric sides and a finished back. Compose it to fill roughly three quarters of the opening view. Use one daylight sun, soft sky fill and contact shadows consistent with terrain and structures. Put the tee on a raised shelf, a kidney-shaped sand bunker inside the hook and a low green above a breaking shore wave. Include a folded push trolley, a thin flag and a section through the dune roots.

## Daylight and materials

Light it with honey-coloured evening sun, accentuating mowing stripes through blade direction and roughness. Sand-grain ridges cast shallow shadows. Contrasting rough should have actual long blades with bright tips.

## Environmental motion

- Give the ball an airborne arc, crosswind drift, a damped first bounce and frictional roll on the sloping green. Sample the ground normal under it. A low approach into rough should lose speed more rapidly.
- The flag responds to the same breeze as the ball aloft. Grass at ground level experiences less wind than the flag tip, and the ball’s shadow tightens as it lands. Waves below break only on the outer shelf.

## Cinematic camera

Compose the opening along the comma, with the pin partly against blue sea. The reverse orbit must still show the ball path through its moving shadow without a permanent trajectory overlay.

Start with **Cinematic** on. Move the camera through a continuous **360° orbit** around a fixed point at the visual centre of the diorama, one full revolution about every 90 seconds. Use an elevated orthographic three-quarter view, stable radius, level horizon and constant angular speed through the loop seam. Keep the entire miniature framed with a little sky or breathing room on every bearing. Keep terrain, sunlight, weather and simulation in world coordinates.

Show a labelled **Cinematic** toggle. Dragging takes over with damped manual orbit. Wheel or pinch zooms within bounds. Re-enabling Cinematic eases back onto the circle from the current bearing. **Reset View** restores the opening composition. Camera controls must preserve the current physical state.

## Physics check

Add “Play the shot” and a choice of calm or breezy conditions. Replay from the same tee and initial velocity, and let the landing points diverge visibly across the green.

## Build and output

Deliver one self-contained HTML file that opens locally and works offline. Inline the actual Three.js runtime, scene code, shaders, UI and styles. Generate every mesh, texture, sky, reflection environment and particle in code. Use no external assets, runtime downloads, companion files or build step for the viewer.

Use a fixed seed for placement and repeatable forcing. Advance physics independently of render rate. Instance fine vegetation, reuse particles and cap pixel ratio. Start with the scene alive and demonstrate its main event automatically. Allow the viewer to repeat the physics check. If browser testing is available, inspect the event from both sides and run Cinematic through a complete revolution and a manual takeover. Return only the finished HTML.