# Rain Hat Mesa

Make a freestanding basalt mushroom rock with a grassy top and a circle of tiny white tents below its overhang. A slanting sunshower draws a changing dry footprint around the pedestal.

## The miniature

Make a photorealistic real-time Three.js mini-world diorama. Give the bounded landscape a connected top, volumetric sides and a finished back. Compose it to fill roughly three quarters of the opening view. Use one daylight sun, soft sky fill and contact shadows consistent with terrain and structures. Build an irregular cap that overhangs much farther on one side. Add two guyed tents under cover and one outside, a kettle hung from a tripod and a low seep draining out of the bare earth.

## Daylight and materials

Use sun from outside the shower and neutral grey-blue shade underneath the cap. Wet canvas darkens unevenly from its exposed face. Reflect the bright sky in the small new puddles.

## Environmental motion

- Give rain a fall speed and a sideways wind component. Test drops against the cap and tents. When wind changes direction, the edge of the dry zone should move across the ground according to the angle of falling drops.
- Water caught on the turf drains slowly to two low notches. Spouts from those notches can wet sheltered ground after the rain has moved away. Let grass on top bend into the wind and tent lines flex under gusts.

## Cinematic camera

Open on the long-overhang side, with one canvas tent visibly half inside the rain curtain. Keep the outline of the cap and the dry ring readable around the rest of the orbit.

Start with **Cinematic** on. Move the camera through a continuous **360° orbit** around a fixed point at the visual centre of the diorama, one full revolution about every 90 seconds. Use an elevated orthographic three-quarter view, stable radius, level horizon and constant angular speed through the loop seam. Keep the entire miniature framed with a little sky or breathing room on every bearing. Keep terrain, sunlight, weather and simulation in world coordinates.

Show a labelled **Cinematic** toggle. Dragging takes over with damped manual orbit. Wheel or pinch zooms within bounds. Re-enabling Cinematic eases back onto the circle from the current bearing. **Reset View** restores the opening composition. Camera controls must preserve the current physical state.

## Physics check

Add “Swing shower wind”. One sheltered tent begins to collect oblique rain while the other stays mostly dry. Old wet patches persist and the gravity-fed notches remain in the same places.

## Build and output

Deliver one self-contained HTML file that opens locally and works offline. Inline the actual Three.js runtime, scene code, shaders, UI and styles. Generate every mesh, texture, sky, reflection environment and particle in code. Use no external assets, runtime downloads, companion files or build step for the viewer.

Use a fixed seed for placement and repeatable forcing. Advance physics independently of render rate. Instance fine vegetation, reuse particles and cap pixel ratio. Start with the scene alive and demonstrate its main event automatically. Allow the viewer to repeat the physics check. If browser testing is available, inspect the event from both sides and run Cinematic through a complete revolution and a manual takeover. Return only the finished HTML.