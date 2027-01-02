# Coral Island and Beach

Create a pocket coral cay with a crescent reef on one side and a completely sheltered landing beach on the other. Let the viewer follow one swell around both horns of the reef.

## The miniature

Make a photorealistic real-time Three.js mini-world diorama. Give the bounded landscape a connected top, volumetric sides and a finished back. Compose it to fill roughly three quarters of the opening view. Use one daylight sun, soft sky fill and contact shadows consistent with terrain and structures. Build a raised sandy centre with two breadfruit trees, a woven fish basket, a palm-leaf shade and a dugout drawn above the wet line. Reveal the dark base of the reef under pale coral rubble in the side elevation.

## Daylight and materials

Use clear tropical daylight. Give deep water a blue-green body and shallow water the colour of its sandy bed. Sparse trade clouds move soft shadows across sea, treetops and beach in turn.

## Environmental motion

- Split incoming wave fronts around the reef. They break white on the exposed rim, lose amplitude over the crest and wrap towards the landing in two smaller trains. Give the meeting fronts a moving pattern of short peaks.
- Let buoyant seagrass fragments mark entry through one breach and return through a deeper gap. Fringing grass bends inland while the sheltered beach only receives a thin intermittent wash.

## Cinematic camera

Start off the broken reef rim, then arc to the lagoon side without losing either horn. Preserve the base silhouette against a pale sea-coloured backdrop.

Start with **Cinematic** on. Move the camera through a continuous **360° orbit** around a fixed point at the visual centre of the diorama, one full revolution about every 90 seconds. Use an elevated orthographic three-quarter view, stable radius, level horizon and constant angular speed through the loop seam. Keep the entire miniature framed with a little sky or breathing room on every bearing. Keep terrain, sunlight, weather and simulation in world coordinates.

Show a labelled **Cinematic** toggle. Dragging takes over with damped manual orbit. Wheel or pinch zooms within bounds. Re-enabling Cinematic eases back onto the circle from the current bearing. **Reset View** restores the opening composition. Camera controls must preserve the current physical state.

## Physics check

Add “Trace a wave” to tint a few short crest segments for one passage. They should separate at the reef and reach the beach at different times, with visibly less height.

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
- Give the water solid sides in the same colour as the water, joined to the top with no gap, so it does not look like a flat disk floating in mid air.
- Read and write only inside this session's own working directory. Do not inspect, copy or edit files in sibling model folders.

DO NOT TOUCH OR LOOK AT ANY FILES OUTSIDE THIS WORKSPACE OR IN ANY OTHER DSH WORKSPACES. DO NOT READ OR COPY CODE FROM ANY OTHER WORKSPACES.