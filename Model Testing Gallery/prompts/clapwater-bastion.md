# Clapwater Bastion

Build a horseshoe sea wall enclosing the remains of a tiny grassed signal fort. Outside the near-vertical wall, waves reflect into their successors and form a row of almost stationary peaks.

## The miniature

Make a photorealistic real-time Three.js mini-world diorama. Give the bounded landscape a connected top, volumetric sides and a finished back. Compose it to fill roughly three quarters of the opening view. Use one daylight sun, soft sky fill and contact shadows consistent with terrain and structures. Keep the battery purely architectural: grass parapets, two flagstaff sockets, a rain cistern and a little arched stair to a landing. Break one end of the masonry into a shallow rubble ramp.

## Daylight and materials

Use high golden sunlight across the wave crests, cool fill in the arch and restrained white foam. Keep the fort grass a natural green and show darker stone above the waterline where it has been repeatedly splashed.

## Environmental motion

- Launch a modest consistent swell towards the intact wall and generate a reflected component from its face. Near the wall the interference pattern has nodes and higher peaks. The sloped rubble dissipates more energy and produces a weaker return.
- Move small floats on the actual water surface. Two near different parts of the standing pattern show different heave even though both are tethered. Spray begins when a peak reaches a projecting step.

## Cinematic camera

Open obliquely along the courses of stone so repeated peaks line up in front of them. Include both intact and broken ends as landmarks throughout the circle.

Start with **Cinematic** on. Move the camera through a continuous **360° orbit** around a fixed point at the visual centre of the diorama, one full revolution about every 90 seconds. Use an elevated orthographic three-quarter view, stable radius, level horizon and constant angular speed through the loop seam. Keep the entire miniature framed with a little sky or breathing room on every bearing. Keep terrain, sunlight, weather and simulation in world coordinates.

Show a labelled **Cinematic** toggle. Dragging takes over with damped manual orbit. Wheel or pinch zooms within bounds. Re-enabling Cinematic eases back onto the circle from the current bearing. **Reset View** restores the opening composition. Camera controls must preserve the current physical state.

## Physics check

Add “Reflect one wave packet”. Show it reach the straight wall, travel outward and overlap the next incoming packet. Rings should not originate behind the fort.

## Build and output

Deliver one self-contained HTML file that opens locally and works offline. Inline the actual Three.js runtime, scene code, shaders, UI and styles. Generate every mesh, texture, sky, reflection environment and particle in code. Use no external assets, runtime downloads, companion files or build step for the viewer.

Use a fixed seed for placement and repeatable forcing. Advance physics independently of render rate. Instance fine vegetation, reuse particles and cap pixel ratio. Start with the scene alive and demonstrate its main event automatically. Allow the viewer to repeat the physics check. If browser testing is available, inspect the event from both sides and run Cinematic through a complete revolution and a manual takeover. Return only the finished HTML.

DO NOT TOUCH OR LOOK AT ANY FILES OUTSIDE THIS WORKSPACE OR IN ANY OTHER DSH WORKSPACES. DO NOT READ OR COPY CODE FROM ANY OTHER WORKSPACES.