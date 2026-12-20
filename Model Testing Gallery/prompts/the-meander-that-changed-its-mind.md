# The Meander That Changed Its Mind

Make a ribbon of river curl almost all the way around a little orchard, with an exaggeratedly narrow neck of soft ground between the two bends. Let a single flood turn the peninsula into an island.

## The miniature

Make a photorealistic real-time Three.js mini-world diorama. Give the bounded landscape a connected top, volumetric sides and a finished back. Compose it to fill roughly three quarters of the opening view. Use one daylight sun, soft sky fill and contact shadows consistent with terrain and structures. Place pollarded trees on the inside gravel bar, a disused orchard ladder and one grass track across the neck. Expose a darker wet layer under the dry cap and a crescent of freshly deposited pale gravel beside the old channel.

## Daylight and materials

Use a sunny afternoon breaking through rainclouds. Keep upstream water slightly brown after the rain and isolated slack water greener. Use the tree shadows as a stationary reference while the banks change.

## Environmental motion

- Set the opening flow below the neck height. A flood pulse overtops the lowest strip and erodes material only where water crosses. As the cut deepens, progressively divert more flow through the shorter path.
- Slow the old bend once the shortcut takes discharge. Release one pale orchard windfall before the breach and one after. The first should travel the long bend, the second can enter the new cut.

## Cinematic camera

Open high over the neck so both approaches and the grassy saddle are visible. Give the outer bank a recognisable gravel cross section for the far half of the orbit.

Start with **Cinematic** on. Move the camera through a continuous **360° orbit** around a fixed point at the visual centre of the diorama, one full revolution about every 90 seconds. Use an elevated orthographic three-quarter view, stable radius, level horizon and constant angular speed through the loop seam. Keep the entire miniature framed with a little sky or breathing room on every bearing. Keep terrain, sunlight, weather and simulation in world coordinates.

Show a labelled **Cinematic** toggle. Dragging takes over with damped manual orbit. Wheel or pinch zooms within bounds. Re-enabling Cinematic eases back onto the circle from the current bearing. **Reset View** restores the opening composition. Camera controls must preserve the current physical state.

## Physics check

Add “Flood the neck”. Hold the altered terrain after the event and provide Replay to restore the original peninsula. Lower water should continue using the newly cut channel.

## Build and output

Deliver one self-contained HTML file that opens locally and works offline. Inline the actual Three.js runtime, scene code, shaders, UI and styles. Generate every mesh, texture, sky, reflection environment and particle in code. Use no external assets, runtime downloads, companion files or build step for the viewer.

Use a fixed seed for placement and repeatable forcing. Advance physics independently of render rate. Instance fine vegetation, reuse particles and cap pixel ratio. Start with the scene alive and demonstrate its main event automatically. Allow the viewer to repeat the physics check. If browser testing is available, inspect the event from both sides and run Cinematic through a complete revolution and a manual takeover. Return only the finished HTML.