# 067 — Swan Boats at the Reed Fair

Build a summer fair on a lake island, with a striped ticket kiosk, a small carousel and two white swan pedal boats circling a bed of reeds. Two crossing wakes briefly make a chequered pattern on the open water.

## The miniature

Make a photorealistic real-time Three.js mini-world diorama. Give the bounded landscape a connected top, volumetric sides and a finished back. Compose it to fill roughly three quarters of the opening view. Use one daylight sun, soft sky fill and contact shadows consistent with terrain and structures. Model an oval central island, a little landing with short steps, two tethered bunting poles and a patch of worn grass around the carousel. Shape the swan bodies into real hulls and seat pairs of tiny riders low inside them.

## Daylight and materials

Use clean midday light with white cumulus and soft blue fill. Give the swans satin paint and bright reflected undersides. The kiosk’s stripes should break up across disturbed water and stay clear in the quiet corner.

## Environmental motion

- Give each boat a different curved route and forward speed. Generate finite wakes at their positions, propagating after emission. The wakes should cross and superpose, then separate again. The boats remain on distinct lanes.
- Reeds just inside the crossing bend at the base with water drag and at the tips with wind. Bunting on shore follows the wind alone. Carousel movement is slow enough to keep the wakes as the main subject.

## Cinematic camera

Open over the kiosk roof looking down the two crossing wake lines. Let the full circuit show the open lane behind the island and the carousel’s hand-painted back panels.

Start with **Cinematic** on. Move the camera through a continuous **360° orbit** around a fixed point at the visual centre of the diorama, one full revolution about every 90 seconds. Use an elevated orthographic three-quarter view, stable radius, level horizon and constant angular speed through the loop seam. Keep the entire miniature framed with a little sky or breathing room on every bearing. Keep terrain, sunlight, weather and simulation in world coordinates.

Show a labelled **Cinematic** toggle. Dragging takes over with damped manual orbit. Wheel or pinch zooms within bounds. Re-enabling Cinematic eases back onto the circle from the current bearing. **Reset View** restores the opening composition. Camera controls must preserve the current physical state.

## Physics check

Add “Coast blue boat”. Its riders stop pedalling, the hull slows and the wake gradually weakens. The previous pattern still travels across the lake after the boat has left it.

## Build and output

Deliver one self-contained HTML file that opens locally and works offline. Inline the actual Three.js runtime, scene code, shaders, UI and styles. Generate every mesh, texture, sky, reflection environment and particle in code. Use no external assets, runtime downloads, companion files or build step for the viewer.

Use a fixed seed for placement and repeatable forcing. Advance physics independently of render rate. Instance fine vegetation, reuse particles and cap pixel ratio. Start with the scene alive and demonstrate its main event automatically. Allow the viewer to repeat the physics check. If browser testing is available, inspect the event from both sides and run Cinematic through a complete revolution and a manual takeover. Return only the finished HTML.