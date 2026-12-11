# Mount Fuji

Create one complete, self-contained HTML file for **Mount Fuji**, a photorealistic, real-time 3D miniature. Use any rendering library or native browser graphics API. Embed every required runtime, dependency, shader and style in the HTML. Generate the entire world in code. The scene must start playing on its own when opened from disk, with optional camera controls and sound.

## Framing and solid ground

Make a Japanese landscape miniature from the Chureito Pagoda overlook in Fujiyoshida. In the opening shot, frame Mount Fuji in the centre-left distance with the red pagoda close on the right and a low spread of town roofs between them. Use a deep tile and deliberately compress the real separation between the mountain and overlook while preserving their relative directions.

- Build the rounded display base as one watertight solid. Join its top, side layers and underside at shared boundary vertices. Model and shade the top according to the real site layout below, with each area of ground cover in its actual position. The warm off-white studio floor is visible only outside the model footprint and receives the plinth’s contact shadow.
- Build the named opening view as a reproducible orthographic isometric shot, about 35° above horizontal. On a wide display let the model fill about three quarters of the available width, or use height as the limiting dimension for tall landmarks. Leave air around the highest point and the entire base at every default orbit angle.

## Real surroundings

Use the view from Arakurayama Sengen Park in Fujiyoshida. Put the observation terrace uphill behind the Chureito Pagoda, the shrine approach and its long stairway below, and the cherry-covered hillside between lookout and city. Lay out Fujiyoshida’s built-up basin below the park, with Mount Fuji rising separately beyond the town. Keep the familiar arrangement of pagoda on the right and Fuji on the left-centre in the opening view.

Build part of the 398-step ascent with real stepped landings and a path into the cherry trees. Let the town read as streets and compact rooftops at a genuinely lower level. Compress the real distance to the volcano only in the distant terrain. This viewpoint looks across the town. The foreground belongs to the hillside park and its trees.

## Landmark and construction

Shape Fuji as a broad volcanic cone with an irregular summit rim, subtle gullies and small variations in the shoulder slopes. Keep the upper snow line broken into fingers running down those gullies. Build the pagoda as five distinct, progressively smaller roof storeys, with dark projecting eaves, vermilion supports and a slender ringed finial.

- Build the cone from a continuous radial height field with an asymmetric rim and a few strong drainage lines, then refine the topography with smaller, correlated gullies. Use slope and exposure to leave wind-scoured interruptions in the snow. Put the wooded overlook and the mountain on different depth planes within the same solid display terrain.

## Setting and physical support

Set the pagoda on its own wooded hillside. Add a stair landing, a railing, a band of cherry trees and rows of compact grey town roofs farther down the slope. Build mountain, town and overlook as three pieces of real relief within one base so the opposite view shows their depth and side profiles.

- Give the pagoda five stacked roof assemblies, each with a real underside, eased ridge, gutter line and bracketed support. Carry the columns into the storey below. Model several cherry trunks with spreading main limbs, secondary forks, twigs and clusters of individually oriented blossoms. Leave a branch-framed gap toward the town and the mountain shoulder.
- Use the same ground or floor heights for the visible geometry, foot contacts and placement of fixtures. Give railings, steps, overhangs and projecting details real thickness and a visible means of support. Finish all sides of anything the orbit reveals.

## Materials and daylight

Use clear spring morning daylight. Let the snow retain blue shadows, keep the town slightly lower in contrast than the pagoda and warm the sunlit cherry crowns at their edges. Apply snow according to elevation and slope orientation with fixed, world-space variation. Leave a clean band of sky around the summit.

- Distinguish vermilion-painted timber from the darker roof finish and the light wood or stone at the stair landing. Let snow retain subtle grain in direct light and blue shading in recesses. Use deep colour and stronger edge contrast on the nearest roof, with a little atmospheric softening over the distant town and cone.
- Use physically based materials with distinct roughness, metal or dielectric response and texture coordinates fixed to each surface. Render at full display resolution, with antialiasing, linear-light shading and one tone-map and output conversion. Model silhouettes and bevels in geometry. Reserve procedural surface maps for finer relief. Exclude pixelation, dithering and low-poly shading. Prioritise the detail visible at close zoom over a target frame rate.
- Use a sun with a finite angular size, soft sky fill and local contact shadows. Penumbrae widen away from contact points. Changing Local Light must update the light direction, sky, shadows, reflections and any practical fixtures together. Retain detail in the brightest material and the deepest open shade.

## Life and the seamless loop

In a 16-second breeze, sway a few nearby cherry boughs from their branch joints and ripple the cuff of a visitor's coat at the railing. Pin trunk bases and feet. Keep the boughs clear of the pagoda's eaves and allow a fleeting view through one gap to the town below.

- For the 16-second breeze, pivot the heavy limbs a little at their forks and put a larger delayed flex in twigs and blossom stems. Make the near branch reach its maximum deflection around second 4. Give the visitor's loose cuff a related response, anchor the cuff at the wrist and leave air between the moving branch and roof.
- Derive all animation from one deterministic **96-second master loop**, including the shorter local cycle above. Match position, orientation, velocity and shader phase across the seam. Seed all variation. People and animals move forward along their route, plant their feet where applicable and turn before travelling back. Check the full swept volume of limbs, wings, wheels and moving equipment against nearby objects.

## Original sound

- Compose an original 16-second phrase with an airy flute-like voice and a soft struck-wood reply. Let the two voices separate into different registers so a rustling branch can be heard between phrases. Give the final note an envelope that rejoins the opening silence.
- Create a thin hillside wind, distant town hum and a close, soft blossom rustle shaped by bending speed. Add a short extra rustle as the leading twig brushes an adjacent blossom cluster just before peak deflection. Log `cherry_rustle` once per local loop at that visible contact.
- Synthesize the music, ambience and action cues with the Web Audio API. Start silently. On the first click or tap, create or resume a single audio context and start at the current scene phase. Show a small **Click for sound** hint and a mute toggle. Ramp gains on pause and resume, and crossfade looping ambience so the seam is quiet.
- Log audio unlock, music and ambience starts, and the named action cue with its scene time. Schedule each cue once per crossing of its trigger time. Pausing, changing camera modes and resizing must not stack audio voices or replay a cue.

## Camera and UI

- Start **CINEMATIC** at the authored home angle and make one level 360° orbit in 96 seconds, centred on the scene. Drag to orbit with easing, and use wheel or pinch to zoom. Manual input hands control to the viewer. Switching Cinematic off holds the bearing while life in the scene continues.
- Set **Mount Fuji** in a large, elegant system serif at the lower left, with “Fujiyoshida, Japan” and the hint “Drag to orbit · Scroll to zoom”. Place small **CINEMATIC** and **RESET VIEW** buttons at the lower right. Reset returns to the fixed home shot and original zoom. Keep left/right quarter-turn, **Snap 90°** and **Local Light** controls within reach. Snap relative to the home bearing. Offer Dawn, Midday, Golden Hour and Night, starting in the daylight specified above.
- **Space** pauses or resumes. **R** restores the opening frame and fixed home camera. **H** hides or shows the UI. Fade the UI after about ten idle seconds and wake it on pointer movement, touch or keyboard focus. Let the canvas receive gestures everywhere outside the controls. Fill the browser window and resize the canvas and orthographic projection together.

## Visual acceptance

**Check the site layout.** Look down past the pagoda to identify the stair, wooded slope, town and mountain in depth order. During a quarter-turn, the near cherry branches and pagoda should pass in front of the rooftops with much stronger parallax than the distant cone.

As the camera rounds the side, the pagoda should visibly change position relative to the mountain through parallax. The snow pattern must follow the volcano from the back, and all five separate eaves should still cast small shadows on the structure below.

- At the opening bearing, zoom in enough to distinguish five separate eaves and their support shadows. Turn 90° and inspect the near pagoda's parallax against Fuji. The town and cone should show new side surfaces, and the snow fingers should stay within their own gullies.
- Hold the camera on the nearest branch through seconds 3–5. Verify the brush between blossom clusters, the delayed tip flex and clearance above the roof. Check that the logged rustle belongs to that moving tree even while a manual orbit changes its on-screen position.

## Testing protocol and delivery

1. **Test the actual HTML in local headed Chromium** using Playwright with `headless: false` or a browser MCP connected to that local headed browser. Open the file from disk with networking disabled. Inspect the rendered canvas, failed requests, browser console and shader diagnostics. Resolve startup errors and verify zero external requests.
2. Capture the home shot, a quarter-turn, the reverse side and the two close-ups or action states above. Hide the UI, capture a raised overview, and verify the named surroundings and their relative positions against the site-layout check. Repeat the framing check at desktop and narrow portrait sizes. Exercise drag, zoom, Cinematic, Reset View, both quarter-turns, Snap, the light presets and UI fade/wake. Judge the pixels in the captured frames.
3. Play through the featured action in real time. Compare actual renders one frame before the 96-second wrap, at the opening pose and one frame after. Check the direction and speed of each moving feature, plus the camera and shadows. A temporary deterministic seek is useful for reproducing views. Check the transition in playback as well.
4. Click for sound, observe the named event against its visible trigger, then pause, resume and mute. Check event counts and nonzero analyser output while playing. Listen when audio monitoring is available. Log entries establish event timing only. Claim a visual check passed only after observing it in the headed browser. Mark any unavailable verification as unverified in an HTML comment.

Return only the finished HTML source, from `<!doctype html>` through `</html>`. Inline all code and generate all textures, meshes, reflections and sound. The file must run offline without a build step, CDN, fetched image, font, audio file or model.