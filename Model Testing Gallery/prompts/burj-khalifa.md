# Burj Khalifa

Create one complete, self-contained HTML file for **Burj Khalifa**, a photorealistic, real-time 3D miniature. Use any rendering library or native browser graphics API. Embed every required runtime, dependency, shader and style in the HTML. Generate the entire world in code. The scene must start playing on its own when opened from disk, with optional camera controls and sound.

## Framing and solid ground

Build Dubai's Burj Khalifa with part of Burj Lake, the low mall frontage and a line of palms. Begin above the waterfront on a three-quarter bearing between two of the tower's wings. Fit the very tip of the spire and the nearest promenade into the same shot, then leave the lake sufficient width to reflect a long part of the shaft.

- Build the rounded display base as one watertight solid. Join its top, side layers and underside at shared boundary vertices. Model and shade the top according to the real site layout below, with each area of ground cover in its actual position. The warm off-white studio floor is visible only outside the model footprint and receives the plinth’s contact shadow.
- Build the named opening view as a reproducible orthographic isometric shot, about 35° above horizontal. On a wide display let the model fill about three quarters of the available width, or use height as the limiting dimension for tall landmarks. Leave air around the highest point and the entire base at every default orbit angle.

## Real surroundings

Model the distinct Downtown Dubai waterfront at the base of the tower. Give Burj Lake its irregular built edges and include the low grassy island of Burj Park, reached by pedestrian bridges. Place the broad Dubai Mall waterfront on one shore and depict the pedestrian bridge across to the low, warm-toned buildings of Souk Al Bahar. Keep the tower and its podium on land beside the lake.

Shape the park as a continuous patch of maintained lawn with palm planting and walking paths. Let the lake wrap its edge. Model a quiet daytime interval for the Dubai Fountain, with a few submerged fixtures in the lake. Separate the dark water, lighter promenade paving, grass and mall terraces when the site is viewed from above.

## Landmark and construction

Start from a three-lobed Y-shaped footprint around a central core. Make each wing step back at different successive levels so a spiral of setbacks can be followed around the tower. Align the ribs vertically through the setbacks and transition the upper shaft into a slender spire. Keep a substantial podium at the base.

- Use a footprint table that records the length of each of the three wings at each setback. Lofts between successive levels must leave a real terrace roof when a wing shortens. Carry mullions across floor joints and stop them at the correct terrace. Make the last enclosed shaft transition into the spire with a visible shoulder in silhouette.

## Setting and physical support

Build a small shore-side pavilion, a pedestrian bridge and carefully spaced tiny people on the curved promenade. Use one fixed, connected mesh for the visible lake basin, tucked beneath all coping stones, bridge piers and promenade edges. Recess any fountain fixtures in the basin and keep the lake visually calm.

- Shape the podium and lower mall frontage into substantial volumes. Build the promenade around the curved shore, with a kerb return under the pedestrian bridge. Put date palms in visible planting wells. Divide their long fronds into leaflets on the nearest trees and show visitors through a few gaps between the trunks.
- Use the same ground or floor heights for the visible geometry, foot contacts and placement of fixtures. Give railings, steps, overhangs and projecting details real thickness and a visible means of support. Finish all sides of anything the orbit reveals.

## Materials and daylight

Use hazy late-morning desert daylight against a warm ivory backdrop. Reflect procedurally generated sky, water and neighbouring low masses in the glass. Add fine silver fins that catch distinct highlights. Filter horizontal storey bands into a soft tonal gradient at distance to preserve the thin outline of the tower.

- Lay the glass strips back slightly between projecting fins. Give the fins a narrow metallic response and the glass a broader, angle-dependent reflection of the modelled surroundings. Preserve differences in value between adjacent faces. At long range filter repeated storey patterns so the spire edge and the spiral rhythm of the setbacks stay steady.
- Use physically based materials with distinct roughness, metal or dielectric response and texture coordinates fixed to each surface. Render at full display resolution, with antialiasing, linear-light shading and one tone-map and output conversion. Model silhouettes and bevels in geometry. Reserve procedural surface maps for finer relief. Exclude pixelation, dithering and low-poly shading. Prioritise the detail visible at close zoom over a target frame rate.
- Use a sun with a finite angular size, soft sky fill and local contact shadows. Penumbrae widen away from contact points. Changing Local Light must update the light direction, sky, shadows, reflections and any practical fixtures together. Retain detail in the brightest material and the deepest open shade.

## Water, reflections and edges

Use one fixed, connected water object. Keep its world transform fixed and animate the surface in its own coordinates. Render reflections of the actual scene in real time, including moving objects and light changes. Carry the reflective surface right to every meeting with land, stone or a hull. No dark border, uncovered strip, duplicate plane or visible seam.

- Give the lake a camera that reflects the actual tower, curved promenade, bridge and sky, updating with the true view and the selected light preset. Include enough vertical room in the reflected frustum to capture the tower wherever the basin geometry permits. Use fin and storey detail filtered at the reflection's sampling resolution.
- Blend a nozzle pulse into the existing surface normals. Keep the water continuous beneath the bridge and a little inside the irregular shore outline. Test the pulse across both the dark and bright stripes of the reflected facade, and inspect any bright line along the coping. Stone highlights must follow the lit coping, and the water should cover the strip directly below them.

## Life and the seamless loop

Over 24 seconds, let a circular surface disturbance pass through the long tower reflection from one of the lake's submerged nozzles. Stagger the wave phase outward and fade it smoothly while keeping the undisturbed reflection aligned with the building. Leave the promenade still so the viewer can see where the expanding ring crosses the curved shore.

- At second 6 of each 24-second cycle, let one submerged nozzle initiate a low circular pulse. Widen and fade it with distance, and clip its visible crest only at the actual coping. Keep the promenade still. As the ring travels farther from the nozzle it should disturb successively different parts of the reflected facade.
- Derive all animation from one deterministic **96-second master loop**, including the shorter local cycle above. Match position, orientation, velocity and shader phase across the seam. Seed all variation. People and animals move forward along their route, plant their feet where applicable and turn before travelling back. Check the full swept volume of limbs, wings, wheels and moving equipment against nearby objects.

## Original sound

- Write an original 12-second phrase for soft electric-piano tones and a quiet, slowly opening synth pad. Place the higher notes in a descending sequence while the low harmony is held. Keep the pad sufficiently soft that the waterfront still sounds open and spacious.
- Make a quiet city bed with distant tyre noise and a soft wash at the promenade. Give the nozzle a short, low pulse and a surface tick when the ring forms, and log `nozzle_pulse` at second 6. Pan both from the same lake position.
- Synthesize the music, ambience and action cues with the Web Audio API. Start silently. On the first click or tap, create or resume a single audio context and start at the current scene phase. Show a small **Click for sound** hint and a mute toggle. Ramp gains on pause and resume, and crossfade looping ambience so the seam is quiet.
- Log audio unlock, music and ambience starts, and the named action cue with its scene time. Schedule each cue once per crossing of its trigger time. Pausing, changing camera modes and resizing must not stack audio voices or replay a cue.

## Camera and UI

- Start **CINEMATIC** at the authored home angle and make one level 360° orbit in 96 seconds, centred on the scene. Drag to orbit with easing, and use wheel or pinch to zoom. Manual input hands control to the viewer. Switching Cinematic off holds the bearing while life in the scene continues.
- Set **Burj Khalifa** in a large, elegant system serif at the lower left, with “Downtown Dubai, United Arab Emirates” and the hint “Drag to orbit · Scroll to zoom”. Place small **CINEMATIC** and **RESET VIEW** buttons at the lower right. Reset returns to the fixed home shot and original zoom. Keep left/right quarter-turn, **Snap 90°** and **Local Light** controls within reach. Snap relative to the home bearing. Offer Dawn, Midday, Golden Hour and Night, starting in the daylight specified above.
- **Space** pauses or resumes. **R** restores the opening frame and fixed home camera. **H** hides or shows the UI. Fade the UI after about ten idle seconds and wake it on pointer movement, touch or keyboard focus. Let the canvas receive gestures everywhere outside the controls. Fill the browser window and resize the canvas and orthographic projection together.

## Visual acceptance

**Check the site layout.** From the tower side, follow the bridge between the mall and Souk Al Bahar, then turn until the green Burj Park landform has a water edge of its own. The park, mall and souk should still be identifiable with all UI and labels hidden.

Freeze the opening angle, turn 90° and examine the changes in the setbacks. Three distinct wings should be evident as the orbit continues, and reflected stripes must respond to the view while the mullions remain attached to their storeys.

- Capture the home bearing and a quarter-turn at identical zoom. Trace one wing up to its last terrace and check that the continuing core has its own width. Follow a reflected highlight on a fin during the turn to distinguish it from the vertical rib itself.
- Pause before the nozzle pulse, then inspect the water at seconds 6, 9 and 12. At each time the ripple should break a different strip of reflected glass while the bridge and coping remain steady. Verify the logged pulse and check for reflection coverage behind a bridge pier.

## Testing protocol and delivery

1. **Test the actual HTML in local headed Chromium** using Playwright with `headless: false` or a browser MCP connected to that local headed browser. Open the file from disk with networking disabled. Inspect the rendered canvas, failed requests, browser console and shader diagnostics. Resolve startup errors and verify zero external requests.
2. Capture the home shot, a quarter-turn, the reverse side and the two close-ups or action states above. Hide the UI, capture a raised overview, and verify the named surroundings and their relative positions against the site-layout check. Repeat the framing check at desktop and narrow portrait sizes. Exercise drag, zoom, Cinematic, Reset View, both quarter-turns, Snap, the light presets and UI fade/wake. Judge the pixels in the captured frames.
3. Play through the featured action in real time. Compare actual renders one frame before the 96-second wrap, at the opening pose and one frame after. Check the direction and speed of each moving feature, plus the camera and shadows. A temporary deterministic seek is useful for reproducing views. Check the transition in playback as well.
4. Click for sound, observe the named event against its visible trigger, then pause, resume and mute. Check event counts and nonzero analyser output while playing. Listen when audio monitoring is available. Log entries establish event timing only. Claim a visual check passed only after observing it in the headed browser. Mark any unavailable verification as unverified in an HTML comment.

Return only the finished HTML source, from `<!doctype html>` through `</html>`. Inline all code and generate all textures, meshes, reflections and sound. The file must run offline without a build step, CDN, fetched image, font, audio file or model.