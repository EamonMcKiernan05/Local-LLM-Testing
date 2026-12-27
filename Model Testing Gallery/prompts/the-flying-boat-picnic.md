# The Flying Boat Picnic

Build an island lake stop where a little yellow floatplane starts a takeoff run past three empty picnic blankets. The transition from pushing water to planing should be legible in the wake.

DO NOT TOUCH OR LOOK AT ANY FILES OUTSIDE THIS WORKSPACE OR IN ANY OTHER DSH WORKSPACES. DO NOT READ OR COPY CODE FROM ANY OTHER WORKSPACES. 

## The miniature

Make a photorealistic real-time Three.js mini-world diorama. Give the bounded landscape a connected top, volumetric sides and a finished back. Compose it to fill roughly three quarters of the opening view. Use one daylight sun, soft sky fill and contact shadows consistent with terrain and structures. Give the lake a long narrow middle, a spruce-topped shore, a mooring buoy and a low picnic pier. Make two separate floats with stepped hulls, visible struts and a wet stripe that ends as each float lifts.

## Daylight and materials

Use clear warm daylight with high white cloud. The yellow fuselage casts a shadow on the water, and propeller glints remain restrained. Put sparser grass in the bare footpaths between picnic tables.

## Environmental motion

- Accelerate along the long axis. Begin with a broad displacement wave, pitch onto the steps so the wetted contact patch shortens, then lift clear. Spray should originate along the wet portions and cease after losing contact.
- Earlier wakes continue travelling to shore after takeoff. They rock the mooring buoy and break in sequence against the picnic pier while fine wind ripples run across them. The plane banks in a compact circuit over the miniature.

## Cinematic camera

Open across the runway of water rather than following the plane. Keep the fixed orbit target at the lake centre, allowing the plane to cross the frame as it climbs.

Start with **Cinematic** on. Move the camera through a continuous **360° orbit** around a fixed point at the visual centre of the diorama, one full revolution about every 90 seconds. Use an elevated orthographic three-quarter view, stable radius, level horizon and constant angular speed through the loop seam. Keep the entire miniature framed with a little sky or breathing room on every bearing. Keep terrain, sunlight, weather and simulation in world coordinates.

Show a labelled **Cinematic** toggle. Dragging takes over with damped manual orbit. Wheel or pinch zooms within bounds. Re-enabling Cinematic eases back onto the circle from the current bearing. **Reset View** restores the opening composition. Camera controls must preserve the current physical state.

## Physics check

Add “Replay water run”. Pause the physical action immediately after liftoff: there should be a clear gap below the floats, old spray still falling, and a detached wave train heading for shore.

## Build and output

Deliver one self-contained HTML file that opens locally and works offline. Inline the actual Three.js runtime, scene code, shaders, UI and styles. Generate every mesh, texture, sky, reflection environment and particle in code. Use no external assets, runtime downloads, companion files or build step for the viewer.

Use a fixed seed for placement and repeatable forcing. Advance physics independently of render rate. Instance fine vegetation, reuse particles and cap pixel ratio. Start with the scene alive and demonstrate its main event automatically. Allow the viewer to repeat the physics check. If browser testing is available, inspect the event from both sides and run Cinematic through a complete revolution and a manual takeover. Return only the finished HTML.

DO NOT TOUCH OR LOOK AT ANY FILES OUTSIDE THIS WORKSPACE OR IN ANY OTHER DSH WORKSPACES. DO NOT READ OR COPY CODE FROM ANY OTHER WORKSPACES.