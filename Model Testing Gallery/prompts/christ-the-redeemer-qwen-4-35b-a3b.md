# Christ the Redeemer

Create one complete, self-contained HTML file for **Christ the Redeemer**, a photorealistic, real-time 3D miniature. Use any rendering library or native browser graphics API. Embed every required runtime, dependency, shader and style in the HTML. Generate the entire world in code. The scene must start playing on its own when opened from disk, with optional camera controls and sound.

## Framing and solid ground

Build Christ the Redeemer atop Corcovado in Rio de Janeiro. Open from above the public viewing terrace, facing the statue with both hands clear against the sky. Place the terraces, stairs and steep wooded slopes around the monument. Keep the head and arms as the strongest outline, with a sliver of city far below for scale.

- Build the rounded display base as one watertight solid. Join its top, side layers and underside at shared boundary vertices. Model and shade the top according to the real site layout below, with each area of ground cover in its actual position. The warm off-white studio floor is visible only outside the model footprint and receives the plinth’s contact shadow.
- Build the named opening view as a reproducible orthographic isometric shot, about 35° above horizontal. On a wide display let the model fill about three quarters of the available width, or use height as the limiting dimension for tall landmarks. Leave air around the highest point and the entire base at every default orbit angle.

## Real surroundings

Make Corcovado a steep, forested peak inside Tijuca National Park. A small built terrace caps the mountain. The visitor stair, railings and rack-railway arrival belong on the summit approach, with the train emerging from forest below the viewing platform. Carry the Atlantic Forest canopy all the way down the near slopes, broken by exposed rock and the narrow rail cutting.

Orient the statue and viewing terrace toward the city and Guanabara Bay. Use the bay and Sugarloaf as distant directions for the panorama. If a distant ridge or strip of city is included, fix it in that direction and keep its scale subdued. The modelled foreground ends on the steep slopes. Its summit paving should be just large enough for the actual visitor platforms.

## Landmark and construction

Shape the standing figure with a gently bowed head, a broad horizontal arm span nearly equal to the height of the figure, flattened Art Deco folds and open hands. Taper the sleeves toward the wrists and model the robe hanging from the arms into the torso. Give the stone pedestal real depth and leave space below each arm.

- Set the shoulders, elbows and wrists within one continuous arm silhouette. Model the sleeves as heavy fabric volumes with gravity-drawn folds, including the lower edge hanging between wrist and torso. Give the head a projected brow and a jaw that meets the neck. Shape the fingers and cuffs clearly enough to separate an open hand from its sleeve in a side view.

## Setting and physical support

Form the viewing platforms and their balustrades at several levels, with stairs joining real landings. Set a little section of the Corcovado rack railway on the lower, wooded station side. The track should follow the slope and finish outside the principal view. Keep the visitors on the terrace and reserve the track corridor for a small red train.

- Step the visitor platforms around the pedestal, leaving a firm standing surface and a handrail along exposed edges. Build the railway with two running rails, sleepers and a visible central rack on the foreground section. Cut a clear corridor into the wooded slope. Model foreground trunks with branching crowns and forest beyond as layers of varied foliage.
- Use the same ground or floor heights for the visible geometry, foot contacts and placement of fixtures. Give railings, steps, overhangs and projecting details real thickness and a visible means of support. Finish all sides of anything the orbit reveals.

## Materials and daylight

Use bright coastal morning light with soft blue fill below the arms. Generate a restrained, fine triangular soapstone mosaic across the figure in surface coordinates. Let the motif dissolve into pale grey-green at viewing distance. Keep the surrounding Atlantic Forest deeper green and less reflective than the monument.

- Use a fine repeating triangular mosaic on the pale surface, with the smaller pieces changing tone slightly across the robe folds. Reduce its contrast smoothly at the full-island framing. Choose darker, more reflective leaves on some forest crowns and drier matte foliage on others to show the terrain through the canopy.
- Use physically based materials with distinct roughness, metal or dielectric response and texture coordinates fixed to each surface. Render at full display resolution, with antialiasing, linear-light shading and one tone-map and output conversion. Model silhouettes and bevels in geometry. Reserve procedural surface maps for finer relief. Exclude pixelation, dithering and low-poly shading. Prioritise the detail visible at close zoom over a target frame rate.
- Use a sun with a finite angular size, soft sky fill and local contact shadows. Penumbrae widen away from contact points. Changing Local Light must update the light direction, sky, shadows, reflections and any practical fixtures together. Retain detail in the brightest material and the deepest open shade.

## Life and the seamless loop

Over 48 seconds the train rolls slowly out along the visible track, dwells and reverses to the same platform as a short shunting movement. Match wheel rotation to travel and align the body to the rails. Give it sufficient length of clear track at both stopping points.

- During the 48-second train movement, ease away from the platform, come to a full stop at the far limit near second 20, dwell, then shunt back along the same track. Fix wheel rotation to signed rail distance and anchor the car to its bogies. Keep all passengers inside the car and all waiting visitors behind the platform edge.
- Derive all animation from one deterministic **96-second master loop**, including the shorter local cycle above. Match position, orientation, velocity and shader phase across the seam. Seed all variation. People and animals move forward along their route, plant their feet where applicable and turn before travelling back. Check the full swept volume of limbs, wings, wheels and moving equipment against nearby objects.

## Original sound

- Compose an original 16-second phrase from warm, syncopated nylon-string plucks with a mellow sustained bass. Use sparse hand-drum-like transients made from filtered noise. Let the short railway rhythms remain audible through the softer part of the phrase.
- Synthesize canopy air, a few distant birds and a quiet rack-and-wheel rhythm whose rate follows train speed. Give the train a short pneumatic-like settling sound at the far stop. Log `train_stop` once near second 20 and stop the rail ticks while the car is stationary.
- Synthesize the music, ambience and action cues with the Web Audio API. Start silently. On the first click or tap, create or resume a single audio context and start at the current scene phase. Show a small **Click for sound** hint and a mute toggle. Ramp gains on pause and resume, and crossfade looping ambience so the seam is quiet.
- Log audio unlock, music and ambience starts, and the named action cue with its scene time. Schedule each cue once per crossing of its trigger time. Pausing, changing camera modes and resizing must not stack audio voices or replay a cue.

## Camera and UI

- Start **CINEMATIC** at the authored home angle and make one level 360° orbit in 96 seconds, centred on the scene. Drag to orbit with easing, and use wheel or pinch to zoom. Manual input hands control to the viewer. Switching Cinematic off holds the bearing while life in the scene continues.
- Set **Christ the Redeemer** in a large, elegant system serif at the lower left, with “Corcovado, Rio de Janeiro” and the hint “Drag to orbit · Scroll to zoom”. Place small **CINEMATIC** and **RESET VIEW** buttons at the lower right. Reset returns to the fixed home shot and original zoom. Keep left/right quarter-turn, **Snap 90°** and **Local Light** controls within reach. Snap relative to the home bearing. Offer Dawn, Midday, Golden Hour and Night, starting in the daylight specified above.
- **Space** pauses or resumes. **R** restores the opening frame and fixed home camera. **H** hides or shows the UI. Fade the UI after about ten idle seconds and wake it on pointer movement, touch or keyboard focus. Let the canvas receive gestures everywhere outside the controls. Fill the browser window and resize the canvas and orthographic projection together.

## Visual acceptance

**Check the site layout.** Hold the view from behind the figure looking out over the city side. Reverse it to see the rail approach climb through forest to the summit. Check that the city lies below the wooded peak and that the rail corridor and visitor stair each meet their own proper level.

When the camera turns side-on, the arms should gain visible thickness and the robe should remain fully modelled behind them. From the rear, the railway should resolve below the pedestal with no train, tree or hillside intersecting the track.

- Compare the front and side frames. Verify the thickness of the extended arms and that the sleeves join a fully modelled torso, with sky visible under each arm. At the rear, find the red train below the statue and follow the rail alignment through the trees.
- Watch departure, the stop near second 20 and the reversal. The car must come to rest before changing direction, the wheels must reverse with the motion and the rack rhythm must pause at the stop. Inspect the nearest tree trunk during the return.

## Testing protocol and delivery

1. **Test the actual HTML in local headed Chromium** using Playwright with `headless: false` or a browser MCP connected to that local headed browser. Open the file from disk with networking disabled. Inspect the rendered canvas, failed requests, browser console and shader diagnostics. Resolve startup errors and verify zero external requests.
2. Capture the home shot, a quarter-turn, the reverse side and the two close-ups or action states above. Hide the UI, capture a raised overview, and verify the named surroundings and their relative positions against the site-layout check. Repeat the framing check at desktop and narrow portrait sizes. Exercise drag, zoom, Cinematic, Reset View, both quarter-turns, Snap, the light presets and UI fade/wake. Judge the pixels in the captured frames.
3. Play through the featured action in real time. Compare actual renders one frame before the 96-second wrap, at the opening pose and one frame after. Check the direction and speed of each moving feature, plus the camera and shadows. A temporary deterministic seek is useful for reproducing views. Check the transition in playback as well.
4. Click for sound, observe the named event against its visible trigger, then pause, resume and mute. Check event counts and nonzero analyser output while playing. Listen when audio monitoring is available. Log entries establish event timing only. Claim a visual check passed only after observing it in the headed browser. Mark any unavailable verification as unverified in an HTML comment.

Return only the finished HTML source, from `<!doctype html>` through `</html>`. Inline all code and generate all textures, meshes, reflections and sound. The file must run offline without a build step, CDN, fetched image, font, audio file or model.