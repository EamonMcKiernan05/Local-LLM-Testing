# Easter Island Moai

Create one complete, self-contained HTML file for **Easter Island Moai**, a photorealistic, real-time 3D miniature. Use any rendering library or native browser graphics API. Embed every required runtime, dependency, shader and style in the HTML. Generate the entire world in code. The scene must start playing on its own when opened from disk, with optional camera controls and sound.

## Framing and solid ground

Build Ahu Tongariki on Rapa Nui, Chile. Open from the inland viewing area looking along the row of fifteen moai, with the Pacific behind their backs. Angle the camera slightly along the row so their differences read while leaving an opening view in which all fifteen heads can be counted.

- Build the rounded display base as one watertight solid. Join its top, side layers and underside at shared boundary vertices. Model and shade the top according to the real site layout below, with each area of ground cover in its actual position. The warm off-white studio floor is visible only outside the model footprint and receives the plinth’s contact shadow.
- Build the named opening view as a reproducible orthographic isometric shot, about 35° above horizontal. On a wide display let the model fill about three quarters of the available width, or use height as the limiting dimension for tall landmarks. Leave air around the highest point and the entire base at every default orbit angle.

## Real surroundings

At Ahu Tongariki, set the row of fifteen moai between an open grassy viewing plain and the dark, rocky southeast coast of Rapa Nui. Orient their faces inland and their backs to the Pacific. Let the coastline lead toward the Poike headland on one side. The volcanic slopes of Rano Raraku belong inland, beyond the plain on the quarry side.

Keep the seaward strip narrow enough that a person can see grass, ceremonial stonework, lava rock and surf in the same view. Use the inland slope and the distant headland as subdued relief, keeping clear air above the moai. The foreground is an open volcanic grassland with weathered rock, while the breakers meet a rough rocky shore.

## Landmark and construction

Construct the ahu as a long, low ceremonial stone platform with a fitted retaining face. Give each moai a distinct height, shoulder width, brow, nose profile, chin and set of long ears. Continue the forms down to the torsos and hands at the abdomen. Include the single restored reddish pukao among the otherwise bare heads.

- Lay out fifteen distinct standing volumes on Ahu Tongariki before sculpting the features. Each should have its own shoulder line, ears, prominent nose and brow, with the forearms leading down toward the abdomen. Shape the backs and necks as carefully as the faces. Give the single red pukao a stable seating surface and a distinct cylindrical profile.

## Setting and physical support

Set low grass in front and dark volcanic rock on the coastal side. Place tiny visitors behind the viewing boundary, leaving the ceremonial platform clear. Model the visible Pacific as one fixed, connected sheet extending under the rocks and into the recesses along the shore. Make the land have thickness where the tile edge cuts through it.

- Make the platform from fitted retaining faces with a continuous stone top and a different slope or backing treatment on the seaward side where the ground changes. Put dark coastal rock behind the row. On the landward side give the viewing area low grass, thin worn paths and enough setback for the whole line to read from one position.
- Use the same ground or floor heights for the visible geometry, foot contacts and placement of fixtures. Give railings, steps, overhangs and projecting details real thickness and a visible means of support. Finish all sides of anything the orbit reveals.

## Materials and daylight

Use clear late-afternoon sun from the landward side. Let long brows shade the eyes and let the ochre-grey volcanic tuff take a dry, finely pitted finish. Use coarser, warmer red scoria for the pukao. Preserve texture in the shaded backs when the camera looks inland.

- Shade the tuff with fine pores, weather-softened ridges and a restrained spread of grey-brown colour across the statues. Give the pukao coarser grains and a warmer red response. Wet the outer rock faces in a narrow, irregular band close to the water and let the taller grass show its individual branching seed heads at close zoom.
- Use physically based materials with distinct roughness, metal or dielectric response and texture coordinates fixed to each surface. Render at full display resolution, with antialiasing, linear-light shading and one tone-map and output conversion. Model silhouettes and bevels in geometry. Reserve procedural surface maps for finer relief. Exclude pixelation, dithering and low-poly shading. Prioritise the detail visible at close zoom over a target frame rate.
- Use a sun with a finite angular size, soft sky fill and local contact shadows. Penumbrae widen away from contact points. Changing Local Light must update the light direction, sky, shadows, reflections and any practical fixtures together. Retain detail in the brightest material and the deepest open shade.

## Water, reflections and edges

Use one fixed, connected water object. Keep its world transform fixed and animate the surface in its own coordinates. Render reflections of the actual scene in real time, including moving objects and light changes. Carry the reflective surface right to every meeting with land, stone or a hull. No dark border, uncovered strip, duplicate plane or visible seam.

- Use one ocean surface behind the ahu. Reflect the actual seaward rocks, visible platform edges, sky and the backs of the statues wherever the sightline supports them. A live mirrored or scene-capture pass should update as the camera turns and the light changes. Sample a shared long-wave field for displacement, shading normals and the foam trigger at the marked rock.
- Push the unbroken mesh under the irregular coastal rock outline. Let water depth and proximity create the narrow whitening at impact, then fade the foam while keeping the underlying water reflective. Check the back of an exposed rock at the trough and the shore-facing side at the crest.

## Life and the seamless loop

Run a 16-second sequence of long Pacific swells behind the ahu. Make crest direction consistent across the water, and derive the narrow foam bands from wave height and rock proximity on the same surface. The visitors can stand quietly. Let one small patch of grass move in a repeating coastal breeze.

- Shape a 16-second swell set with two different crest strengths that share the same repeat period. Let the stronger wave reach a particular dark rock at second 6, spread foam along its seaward face and subside. Tie grass sway to a softer, delayed coastal wind and leave the visiting group behind the boundary.
- Derive all animation from one deterministic **96-second master loop**, including the shorter local cycle above. Match position, orientation, velocity and shader phase across the seam. Seed all variation. People and animals move forward along their route, plant their feet where applicable and turn before travelling back. Check the full swept volume of limbs, wings, wheels and moving equipment against nearby objects.

## Original sound

- Write a quiet original 16-second piece built from a low hollow wooden tone, a second softly struck resonator and long rests. Set its pace around the ocean swell and keep the surf audible around every note.
- Create the shore sound with a low swell band and a brighter band for foam draining between rocks. Trigger one close wash as the stronger crest reaches the chosen rock. Log `reef_wash` at second 6 and place the cue behind the statues on the seaward side.
- Synthesize the music, ambience and action cues with the Web Audio API. Start silently. On the first click or tap, create or resume a single audio context and start at the current scene phase. Show a small **Click for sound** hint and a mute toggle. Ramp gains on pause and resume, and crossfade looping ambience so the seam is quiet.
- Log audio unlock, music and ambience starts, and the named action cue with its scene time. Schedule each cue once per crossing of its trigger time. Pausing, changing camera modes and resizing must not stack audio voices or replay a cue.

## Camera and UI

- Start **CINEMATIC** at the authored home angle and make one level 360° orbit in 96 seconds, centred on the scene. Drag to orbit with easing, and use wheel or pinch to zoom. Manual input hands control to the viewer. Switching Cinematic off holds the bearing while life in the scene continues.
- Set **Easter Island Moai** in a large, elegant system serif at the lower left, with “Ahu Tongariki, Rapa Nui” and the hint “Drag to orbit · Scroll to zoom”. Place small **CINEMATIC** and **RESET VIEW** buttons at the lower right. Reset returns to the fixed home shot and original zoom. Keep left/right quarter-turn, **Snap 90°** and **Local Light** controls within reach. Snap relative to the home bearing. Offer Dawn, Midday, Golden Hour and Night, starting in the daylight specified above.
- **Space** pauses or resumes. **R** restores the opening frame and fixed home camera. **H** hides or shows the UI. Fade the UI after about ten idle seconds and wake it on pointer movement, touch or keyboard focus. Let the canvas receive gestures everywhere outside the controls. Fill the browser window and resize the canvas and orthographic projection together.

## Visual acceptance

**Check the site layout.** From the grassy viewing side, count the faces with ocean behind them. From the water side, find the statue backs, open grassy ground and the inland quarry direction. Along the row, the Poike-side coastline should stay anchored to the same end as the camera moves.

At the seaward half-turn, show the backs of the same fifteen statues with no duplicate faces. Foam must gather against the shore without crossing onto the platform, and the tallest figure should keep its own proportions from either end of the row.

- Count fifteen statues in the landward shot, then turn to the seaward side. Check that the backs have their own sculpted forms, the row still has fifteen members and the sole red pukao is attached to the same figure. Look closely at an end statue's connection to the platform.
- Pause at the pronounced crest near second 6, then play through its retreat. The foam must stay with the coastal water and the close wash with the selected rock. Inspect the dark rock-water contact at both crest and trough for a gap or a second water layer.

## Testing protocol and delivery

1. **Test the actual HTML in local headed Chromium** using Playwright with `headless: false` or a browser MCP connected to that local headed browser. Open the file from disk with networking disabled. Inspect the rendered canvas, failed requests, browser console and shader diagnostics. Resolve startup errors and verify zero external requests.
2. Capture the home shot, a quarter-turn, the reverse side and the two close-ups or action states above. Hide the UI, capture a raised overview, and verify the named surroundings and their relative positions against the site-layout check. Repeat the framing check at desktop and narrow portrait sizes. Exercise drag, zoom, Cinematic, Reset View, both quarter-turns, Snap, the light presets and UI fade/wake. Judge the pixels in the captured frames.
3. Play through the featured action in real time. Compare actual renders one frame before the 96-second wrap, at the opening pose and one frame after. Check the direction and speed of each moving feature, plus the camera and shadows. A temporary deterministic seek is useful for reproducing views. Check the transition in playback as well.
4. Click for sound, observe the named event against its visible trigger, then pause, resume and mute. Check event counts and nonzero analyser output while playing. Listen when audio monitoring is available. Log entries establish event timing only. Claim a visual check passed only after observing it in the headed browser. Mark any unavailable verification as unverified in an HTML comment.

Return only the finished HTML source, from `<!doctype html>` through `</html>`. Inline all code and generate all textures, meshes, reflections and sound. The file must run offline without a build step, CDN, fetched image, font, audio file or model.