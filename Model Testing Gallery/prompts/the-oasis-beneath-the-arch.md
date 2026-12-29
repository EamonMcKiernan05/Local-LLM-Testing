# The Oasis beneath the Arch

Build a miniature ochre canyon around a shaded date garden with a desert spring. From one angle the gateway arch frames a shimmering image of the well house beyond a sun-baked gravel strip.

## The miniature

Make a photorealistic real-time Three.js mini-world diorama. Give the bounded landscape a connected top, volumetric sides and a finished back. Compose it to fill roughly three quarters of the opening view. Use one daylight sun, soft sky fill and contact shadows consistent with terrain and structures. Place the cool spring and low grass under a palm grove at one end. Opposite, leave an exposed gravel fan with a squat water jar. The near cut shows gravel over a damp seam meeting the spring level.

## Daylight and materials

Set the scene under bright desert noon light. Give the shaded spring a clear reflection of the date leaves. Above the sunlit gravel, introduce a thin, height-dependent layer of refractive shimmer.

## Environmental motion

- Let the strongest mirage appear only on low sightlines skimming the hot layer and weaken when looking steeply down. Advect small refractive cells upward and downwind. Keep the well house’s actual walls fixed in space.
- A passing cloud shadow cools the gravel with a delay, weakening the shimmer. Water around the spring lip moves under a much smaller breeze, and palm shade stays attached to the crown geometry.

## Cinematic camera

Choose a gravel fan tilted along the opening sightline so rays from an elevated three-quarter view can skim the hot layer. From the other side of the orbit, reveal the real well house beyond the arch.

Start with **Cinematic** on. Move the camera through a continuous **360° orbit** around a fixed point at the visual centre of the diorama, one full revolution about every 90 seconds. Use an elevated orthographic three-quarter view, stable radius, level horizon and constant angular speed through the loop seam. Keep the entire miniature framed with a little sky or breathing room on every bearing. Keep terrain, sunlight, weather and simulation in world coordinates.

Show a labelled **Cinematic** toggle. Dragging takes over with damped manual orbit. Wheel or pinch zooms within bounds. Re-enabling Cinematic eases back onto the circle from the current bearing. **Reset View** restores the opening composition. Camera controls must preserve the current physical state.

## Physics check

Add “Pass cloud over gravel”. Observe the delay between darkening the gravel and calming the distortion. A reflection in the cool spring should stay visible throughout.

## Build and output

Deliver one self-contained HTML file that opens locally and works offline. Inline the actual Three.js runtime, scene code, shaders, UI and styles. Generate every mesh, texture, sky, reflection environment and particle in code. Use no external assets, runtime downloads, companion files or build step for the viewer.

Use a fixed seed for placement and repeatable forcing. Advance physics independently of render rate. Instance fine vegetation, reuse particles and cap pixel ratio. Start with the scene alive and demonstrate its main event automatically. Allow the viewer to repeat the physics check. If browser testing is available, inspect the event from both sides and run Cinematic through a complete revolution and a manual takeover. Return only the finished HTML.

DO NOT TOUCH OR LOOK AT ANY FILES OUTSIDE THIS WORKSPACE OR IN ANY OTHER DSH WORKSPACES. DO NOT READ OR COPY CODE FROM ANY OTHER WORKSPACES.