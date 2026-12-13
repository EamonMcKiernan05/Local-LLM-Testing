# Olive Nets on the Headland

Create a sloping Mediterranean olive grove on a little wedge of pale coastal rock. One tree arches over a harvest net stretched above a dry-stone terrace.

## The miniature

Make a photorealistic real-time Three.js mini-world diorama. Give the bounded landscape a connected top, volumetric sides and a finished back. Compose it to fill roughly three quarters of the opening view. Use one daylight sun, soft sky fill and contact shadows consistent with terrain and structures. Model a leaning trunk with old pruning scars, two forks carrying uneven silvery foliage, three net stakes and a shallow wicker basket at the low corner. Let wild thyme and short grass occupy the shaded gaps between stones.

## Daylight and materials

Use a warm, breezy afternoon with muted blue sea beyond the diorama. Sun on the backs of turning leaves makes silver patches travel through the crown. Fallen olives are satin purple and green in shade.

## Environmental motion

- Shake one fork with a short pulse from a harvesting pole. Fruit detaches preferentially near the shaken branch, falls under gravity, deflects the net and rolls down its curved surface into the basket.
- The breeze continues moving the unshaken foliage. Free corners of the net lift slightly and change the paths of late fruit. Keep the net scooped towards the basket and above protruding stones.

## Cinematic camera

Frame the basket below the bright crown, with the slope of the net obvious from the opening angle. Let a rear orbit view reveal the pole, cloth lacing and roots in the terrace.

Start with **Cinematic** on. Move the camera through a continuous **360° orbit** around a fixed point at the visual centre of the diorama, one full revolution about every 90 seconds. Use an elevated orthographic three-quarter view, stable radius, level horizon and constant angular speed through the loop seam. Keep the entire miniature framed with a little sky or breathing room on every bearing. Keep terrain, sunlight, weather and simulation in world coordinates.

Show a labelled **Cinematic** toggle. Dragging takes over with damped manual orbit. Wheel or pinch zooms within bounds. Re-enabling Cinematic eases back onto the circle from the current bearing. **Reset View** restores the opening composition. Camera controls must preserve the current physical state.

## Physics check

Add “Shake left fork”. The first olives must land below that fork. A gust during their roll should change their routes slightly without lifting olives off the net.

## Build and output

Deliver one self-contained HTML file that opens locally and works offline. Inline the actual Three.js runtime, scene code, shaders, UI and styles. Generate every mesh, texture, sky, reflection environment and particle in code. Use no external assets, runtime downloads, companion files or build step for the viewer.

Use a fixed seed for placement and repeatable forcing. Advance physics independently of render rate. Instance fine vegetation, reuse particles and cap pixel ratio. Start with the scene alive and demonstrate its main event automatically. Allow the viewer to repeat the physics check. If browser testing is available, inspect the event from both sides and run Cinematic through a complete revolution and a manual takeover. Return only the finished HTML.