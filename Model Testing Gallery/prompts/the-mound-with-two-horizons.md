# The Mound with Two Horizons

Make a miniature savanna island dominated by a cathedral termite mound, a low waterhole and a strip of golden speargrass. Give the mound clearly different windward and sheltered sides.

## The miniature

Make a photorealistic real-time Three.js mini-world diorama. Give the bounded landscape a connected top, volumetric sides and a finished back. Compose it to fill roughly three quarters of the opening view. Use one daylight sun, soft sky fill and contact shadows consistent with terrain and structures. Sculpt fluted buttresses from russet earth, little broken caps on abandoned ridges and the dark entrance to an aardvark scrape. Add a thorn tree with a forked shadow and two distant guinea fowl walking through short grass.

## Daylight and materials

Use brilliant late-afternoon sun. Thin red dust glows against the shaded mound, grass heads are pale on the sunny side and the waterhole reflects the thorn tree only where the surface is smooth.

## Environmental motion

- Send a sheet of wind across the grass into the mound. Divert it around the buttresses, shelter the near lee and let two dust streams converge beyond the wake. Emit dust from bare ground where wind is strong enough.
- At the waterhole edge, shallow ripples grow on the exposed side. A few seed heads in the sheltered hollow barely move until the recirculating wind reaches them at a new angle.

## Cinematic camera

Start from the waterhole corner, with the mound mirrored below and its real silhouette above. Give the orbit a view through the fork of the thorn tree on its far side.

Start with **Cinematic** on. Move the camera through a continuous **360° orbit** around a fixed point at the visual centre of the diorama, one full revolution about every 90 seconds. Use an elevated orthographic three-quarter view, stable radius, level horizon and constant angular speed through the loop seam. Keep the entire miniature framed with a little sky or breathing room on every bearing. Keep terrain, sunlight, weather and simulation in world coordinates.

Show a labelled **Cinematic** toggle. Dragging takes over with damped manual orbit. Wheel or pinch zooms within bounds. Re-enabling Cinematic eases back onto the circle from the current bearing. **Reset View** restores the opening composition. Camera controls must preserve the current physical state.

## Physics check

Add “Shift breeze a quarter turn”. Ripples should change direction and the calm grass patch should migrate to a different buttress after a short lag.

## Build and output

Deliver one self-contained HTML file that opens locally and works offline. Inline the actual Three.js runtime, scene code, shaders, UI and styles. Generate every mesh, texture, sky, reflection environment and particle in code. Use no external assets, runtime downloads, companion files or build step for the viewer.

Use a fixed seed for placement and repeatable forcing. Advance physics independently of render rate. Instance fine vegetation, reuse particles and cap pixel ratio. Start with the scene alive and demonstrate its main event automatically. Allow the viewer to repeat the physics check. If browser testing is available, inspect the event from both sides and run Cinematic through a complete revolution and a manual takeover. Return only the finished HTML.

DO NOT TOUCH OR LOOK AT ANY FILES OUTSIDE THIS WORKSPACE OR IN ANY OTHER DSH WORKSPACES. DO NOT READ OR COPY CODE FROM ANY OTHER WORKSPACES.