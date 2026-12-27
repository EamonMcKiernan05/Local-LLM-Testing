# The Island That Makes Its Own Weather

Build a complete, palm-sized volcanic island with four readable faces: a warm grass plain, a forested windward slope, a summit reservoir and a dry village in the lee. A single moist air mass should explain why the four faces look different.

DO NOT TOUCH OR LOOK AT ANY FILES OUTSIDE THIS WORKSPACE OR IN ANY OTHER DSH WORKSPACES. DO NOT READ OR COPY CODE FROM ANY OTHER WORKSPACES. 

## The miniature

Make a photorealistic real-time Three.js mini-world diorama. Give the bounded landscape a connected top, volumetric sides and a finished back. Compose it to fill roughly three quarters of the opening view. Use one daylight sun, soft sky fill and contact shadows consistent with terrain and structures. Carve a crescent harbour under the village. Give the hill a real watershed, a stream with a stone bridge, a waterwheel below the reservoir and a dry track visible from the harbour. Show bedrock and roots around the whole island.

## Daylight and materials

Use natural midmorning sun and a clean horizon, with cloud whites retaining depth. Project shade from the actual cloud mass onto the correct slope. Warm light should remain on the lee-side houses while the forest briefly cools.

## Environmental motion

- Advect moist air from the sea, lift it up the windward slope and build cloud as it rises. Release a shower where condensation is strongest. On descent let the cloud thin, leaving the lee side brighter and relatively dry.
- Water from the shower travels down real runoff paths, raises the reservoir, increases the wheel’s supply and finally enters the harbour. Winds in the exposed grass, sheltered forest and harbour should reflect their own terrain positions.

## Cinematic camera

Open over the harbour, with cloud catching on the far shoulder and the dry houses in front. As the orbit reaches the back of the island, reveal the rain-fed channel that supplies the wheel seen from the village.

Start with **Cinematic** on. Move the camera through a continuous **360° orbit** around a fixed point at the visual centre of the diorama, one full revolution about every 90 seconds. Use an elevated orthographic three-quarter view, stable radius, level horizon and constant angular speed through the loop seam. Keep the entire miniature framed with a little sky or breathing room on every bearing. Keep terrain, sunlight, weather and simulation in world coordinates.

Show a labelled **Cinematic** toggle. Dragging takes over with damped manual orbit. Wheel or pinch zooms within bounds. Re-enabling Cinematic eases back onto the circle from the current bearing. **Reset View** restores the opening composition. Camera controls must preserve the current physical state.

## Physics check

Add “Send moist air”. Make the progression from forming cloud to rain, runoff, wheel response and discoloured harbour water visible over a short time-compressed cycle. The village roofs stay dry on this wind bearing.

## Build and output

Deliver one self-contained HTML file that opens locally and works offline. Inline the actual Three.js runtime, scene code, shaders, UI and styles. Generate every mesh, texture, sky, reflection environment and particle in code. Use no external assets, runtime downloads, companion files or build step for the viewer.

Use a fixed seed for placement and repeatable forcing. Advance physics independently of render rate. Instance fine vegetation, reuse particles and cap pixel ratio. Start with the scene alive and demonstrate its main event automatically. Allow the viewer to repeat the physics check. If browser testing is available, inspect the event from both sides and run Cinematic through a complete revolution and a manual takeover. Return only the finished HTML.

DO NOT TOUCH OR LOOK AT ANY FILES OUTSIDE THIS WORKSPACE OR IN ANY OTHER DSH WORKSPACES. DO NOT READ OR COPY CODE FROM ANY OTHER WORKSPACES.