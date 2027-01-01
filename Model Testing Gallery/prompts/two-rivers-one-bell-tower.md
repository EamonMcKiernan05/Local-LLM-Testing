# Two Rivers, One Bell Tower

Build a miniature confluence beneath a stone bell tower where a milky glacial river meets a clear tea-coloured forest stream. Make the long wavering seam between them visible from the first frame.

## The miniature

Make a photorealistic real-time Three.js mini-world diorama. Give the bounded landscape a connected top, volumetric sides and a finished back. Compose it to fill roughly three quarters of the opening view. Use one daylight sun, soft sky fill and contact shadows consistent with terrain and structures. Shape a Y-shaped landform with dark forested soil on one arm and loose glacial gravel on the other. Give the bell tower a grassy triangular island and two different footbridges connecting it to the banks.

## Daylight and materials

Use bright summer afternoon light. The milky tributary scatters light strongly and hides its bed quickly. The forest arm shows pebbles beneath an amber tint. Both should reflect the same tower and moving sky.

## Environmental motion

- Advect the two water colours as tracers from their actual tributaries. Unequal discharge shifts the dividing seam, which rolls into small mixing eddies farther downstream. Do not average the colours immediately at the junction.
- Send a pale wood chip down each arm. They approach on distinct trajectories and briefly describe different sides of the seam. Ripples from the tower’s bridge piers should follow local current and survive a change of colour.

## Cinematic camera

Start at the downstream point of the Y so the divided water leads the eye to the tower. The rear half of the circuit should clearly separate the two source valleys.

Start with **Cinematic** on. Move the camera through a continuous **360° orbit** around a fixed point at the visual centre of the diorama, one full revolution about every 90 seconds. Use an elevated orthographic three-quarter view, stable radius, level horizon and constant angular speed through the loop seam. Keep the entire miniature framed with a little sky or breathing room on every bearing. Keep terrain, sunlight, weather and simulation in world coordinates.

Show a labelled **Cinematic** toggle. Dragging takes over with damped manual orbit. Wheel or pinch zooms within bounds. Re-enabling Cinematic eases back onto the circle from the current bearing. **Reset View** restores the opening composition. Camera controls must preserve the current physical state.

## Physics check

Add “Surge the clear stream”. The seam should bow towards the glacial bank after the pulse arrives. Water already downstream keeps its earlier tint until new flow reaches it.

## Build and output

Deliver one self-contained HTML file that opens locally and works offline. Inline the actual Three.js runtime, scene code, shaders, UI and styles. Generate every mesh, texture, sky, reflection environment and particle in code. Use no external assets, runtime downloads, companion files or build step for the viewer.

Use a fixed seed for placement and repeatable forcing. Advance physics independently of render rate. Instance fine vegetation, reuse particles, and render at the native device pixel ratio with antialiasing. Start with the scene alive and demonstrate its main event automatically. Allow the viewer to repeat the physics check. If browser testing is available, inspect the event from both sides and run Cinematic through a complete revolution and a manual takeover. Return only the finished HTML.

## Build quality checks
- Visual fidelity comes before frame rate. Do not simplify geometry, strip detail or lower resolution to chase a frame rate; low frame rates are acceptable.
- Render at the native device pixel ratio with antialiasing enabled. Do not downscale the render.
- Give overlapping or touching surfaces a small depth offset so nothing flickers or z-fights. Keep reflections clean, with no black patches from foliage, shoreline props or small dark details. Keep lighting and shadows balanced, and draw shadows across the whole visible scene, not just near the camera.
- If the scene has water, build it as one single continuous, closed 3D volume: the top surface and the side faces are joined at shared vertices, the sides move with the waves, and the water stays inside the diorama bounds. No gaps or seams, no detached wave planes, no water sticking out past the sides, and no coplanar overlap with terrain, sand or shore grass.
- Build trees, bushes and grass as detailed, multi-part forms with connected branches and attached leaves, not blobs or crossed flat cards.
- Rain, snow, spray, falling water and waterfalls move downward under gravity. People, animals, boats and vehicles keep their front facing the direction of travel through turns, without flipping, spinning sideways, vibrating or shaking. Drive all motion from elapsed time, not frame rate, and make every animated path loop cleanly inside its bounds without actors vanishing and respawning.
- Anchor every grounded object, branch, leaf, banner, rope, fruit, prop and body part to its parent surface or joint using shared coordinates, not guessed offsets. No floating rocks, hovering structures, unattached props or detached parts.
- Make the base, terrain plinth, every building wall and every roof a fully closed, watertight, opaque solid on the front, back, left, right and underside, with outward-facing normals or DoubleSide materials so no face turns transparent or shows the inside when the camera orbits.
- Keep interior furniture and fittings strictly inside the walls, and roofs sitting cleanly on top of their walls, never sunk into the ground or upside down. Route moving people, animals, vehicles and boats around walls, doors, tents, bridges, rocks and each other.
- Build people and animals as hierarchical parent-child rigs, so heads, torsos, arms, legs and necks stay attached at the joints. Hands touch the objects they hold, and seated or standing figures do not clip through tables, benches or furniture.
- Keep consistent real-world proportions against one base unit across people, animals, vehicles, boats, furniture and buildings. Check from several camera angles that trees, glass panes, roofs and facades are upright and face the right way.
- Before finishing, inspect rendered screenshots from several angles and points in the loop for stray primitives, debug or helper shapes, circling disks, sliding rain walls, dark edge lines, stray floor shapes and placeholder effects, and remove or rebuild them.
- Complete every planned step in one continuous run without pausing to ask permission to continue. After any fix, re-render and inspect the exact area that failed before reporting it resolved.
- Make the canvas fill 100% of the browser window at any window size or resolution, with no gaps around the edges. Leave out controls that do not work, such as a broken fullscreen button. Size any in-scene signs, plaques or labels so their text fits without stretching or overflowing.
- Keep fog, mist and low cloud in the background distance or at high elevation, so they add depth without hiding the main buildings, vehicles or focal subjects.
- Read and write only inside this session's own working directory. Do not inspect, copy or edit files in sibling model folders.

DO NOT TOUCH OR LOOK AT ANY FILES OUTSIDE THIS WORKSPACE OR IN ANY OTHER DSH WORKSPACES. DO NOT READ OR COPY CODE FROM ANY OTHER WORKSPACES.