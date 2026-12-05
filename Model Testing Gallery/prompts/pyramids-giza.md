# Pyramids of Giza

Create one complete, self-contained HTML file for **Pyramids of Giza**, a photorealistic, real-time 3D miniature. Use any rendering library or native browser graphics API. Embed every required runtime, dependency, shader and style in the HTML. Generate the entire world in code. The scene must start playing on its own when opened from disk, with optional camera controls and sound.

## Framing and solid ground

Make a miniature of the Giza Plateau in Egypt with all three principal pyramids and the Great Sphinx. Open above the southeast edge looking across the Sphinx toward the pyramids. Stagger the three summits across the frame while preserving their real northeast-to-southwest order, from Khufu through Khafre to Menkaure.

- Build the rounded display base as one watertight solid. Join its top, side layers and underside at shared boundary vertices. Model and shade the top according to the real site layout below, with each area of ground cover in its actual position. The warm off-white studio floor is visible only outside the model footprint and receives the plinth’s contact shadow.
- Build the named opening view as a reproducible orthographic isometric shot, about 35° above horizontal. On a wide display let the model fill about three quarters of the available width, or use height as the limiting dimension for tall landmarks. Leave air around the highest point and the entire base at every default orbit angle.

## Real surroundings

Model the edge of a real limestone plateau. The Sphinx and Khafre’s Valley Temple sit toward the lower eastern part of the site. Let the causeway climb from that side toward Khafre’s pyramid, passing above the Sphinx enclosure. Cluster the low, rectangular mastaba tombs in organised cemetery blocks around Khufu. Preserve open stony desert beyond the monuments to the west.

Show exposed pale limestone, dusty tracks and windblown sand in hollows. Take the eastern edge of the scene down toward the lower ground and a restrained strip of present-day Giza rooftops toward Nazlet el-Samman. Keep the town beyond the archaeological precinct and the western desert open. The Nile lies farther away from this crop.

## Landmark and construction

Give the three square footprints approximate side-length ratios of 1.00, 0.94 and 0.45. Build Khufu with a subtly truncated summit and exposed limestone courses. Let Khafre rise from a slightly higher piece of the plateau and retain a distinct, smoother casing cap near the top. Keep Menkaure much smaller and give its lower courses a darker, pinker granite tone.

- Set out all three square plans on the plateau before generating any courses. Keep the face planes and corner ridges straight as the height rises. Use a height-dependent blend from actual stepped silhouettes at the bases and edges to a filtered field of blocks on the broad faces. Shape Khafre's cap as a smoother outer casing with a distinct lower boundary.

## Setting and physical support

Shape the Sphinx as a reclining lion body with a human head facing east, cut into its enclosure on the lower ground east of Khafre. Model forepaws and haunches clearly. Add a stretch of causeway and small mastaba roofs. Keep the gaps between monuments broad enough that the Sphinx reads as a separate site element.

- Cut the Sphinx enclosure down into the existing plateau. Join the human head and headdress to a long leonine body with forepaws, elbows, a narrowing waist and grounded hindquarters. Set a low stretch of causeway against the terrain and make its edge disappear into dust in a few places. Preserve the open desert between these elements.
- Use the same ground or floor heights for the visible geometry, foot contacts and placement of fixtures. Give railings, steps, overhangs and projecting details real thickness and a visible means of support. Finish all sides of anything the orbit reveals.

## Materials and daylight

Use low, clear morning sun across the courses. Pick one face of each pyramid up in warm cream and the next in cooler ochre. Generate a few actual stepped courses near edges and base, blend into a filtered stone pattern at distance and keep the slopes planar.

- Give the lighter limestone a dry diffuse response with fine fractured edges, and let Menkaure's lower band show a coarser granite grain. Place drifts in sheltered hollows and leave wind-combed ripples on the exposed sand between track marks. Give the camels a darker contact shadow at each planted hoof.
- Use physically based materials with distinct roughness, metal or dielectric response and texture coordinates fixed to each surface. Render at full display resolution, with antialiasing, linear-light shading and one tone-map and output conversion. Model silhouettes and bevels in geometry. Reserve procedural surface maps for finer relief. Exclude pixelation, dithering and low-poly shading. Prioritise the detail visible at close zoom over a target frame rate.
- Use a sun with a finite angular size, soft sky fill and local contact shadows. Penumbrae widen away from contact points. Changing Local Light must update the light direction, sky, shadows, reflections and any practical fixtures together. Retain detail in the brightest material and the deepest open shade.

## Life and the seamless loop

A handler and two camels follow a broad 96-second oval on the open desert side, with wide turns and no route across the Sphinx enclosure. Sample hoof contact from the plateau height. Let the animals move out of phase and keep their leads slack enough to turn without crossing.

- Keep the handler ahead and slightly inside the caravan's 96-second oval. Use generous bends for both following camels, offset their step phases and solve each slack lead from the hand or halter endpoints. Arrange one clearly visible near-side hoof plant around second 24 and give it a short compression of the soft track surface.
- Derive all animation from one deterministic **96-second master loop**, including the shorter local cycle above. Match position, orientation, velocity and shader phase across the seam. Seed all variation. People and animals move forward along their route, plant their feet where applicable and turn before travelling back. Check the full swept volume of limbs, wings, wheels and moving equipment against nearby objects.

## Original sound

- Write an original 24-second phrase from a low plucked bass and a second, higher string voice. Give the bass a long, dry decay and leave open space between the upper notes. Use the caravan's walking rhythm as a quiet pulse beneath the phrase.
- Synthesize open desert wind and distinct soft sand footfalls. Shape the near camel's planted-hoof sound from a muted low thump and a short granular scrape, logging `near_hoof` at the marked plant around second 24. Put the sound on the ground beneath that hoof.
- Synthesize the music, ambience and action cues with the Web Audio API. Start silently. On the first click or tap, create or resume a single audio context and start at the current scene phase. Show a small **Click for sound** hint and a mute toggle. Ramp gains on pause and resume, and crossfade looping ambience so the seam is quiet.
- Log audio unlock, music and ambience starts, and the named action cue with its scene time. Schedule each cue once per crossing of its trigger time. Pausing, changing camera modes and resizing must not stack audio voices or replay a cue.

## Camera and UI

- Start **CINEMATIC** at the authored home angle and make one level 360° orbit in 96 seconds, centred on the scene. Drag to orbit with easing, and use wheel or pinch to zoom. Manual input hands control to the viewer. Switching Cinematic off holds the bearing while life in the scene continues.
- Set **Pyramids of Giza** in a large, elegant system serif at the lower left, with “Giza Plateau, Egypt” and the hint “Drag to orbit · Scroll to zoom”. Place small **CINEMATIC** and **RESET VIEW** buttons at the lower right. Reset returns to the fixed home shot and original zoom. Keep left/right quarter-turn, **Snap 90°** and **Local Light** controls within reach. Snap relative to the home bearing. Offer Dawn, Midday, Golden Hour and Night, starting in the daylight specified above.
- **Space** pauses or resumes. **R** restores the opening frame and fixed home camera. **H** hides or shows the UI. Fade the UI after about ten idle seconds and wake it on pointer movement, touch or keyboard focus. Let the canvas receive gestures everywhere outside the controls. Fill the browser window and resize the canvas and orthographic projection together.

## Visual acceptance

**Check the site layout.** From the east, trace the climb from Valley Temple and Sphinx to the higher pyramid ground. In the reverse view distinguish the edge of town from the open desert. The Sphinx should sit within a cut enclosure, with stone faces visible above its floor.

During the orbit, the distinctive casing cap must remain attached to the middle pyramid. A slide past the Sphinx should reveal the depth of its enclosure, and the smallest pyramid should read as smaller from every direction.

- Compare the three pyramids from adjacent quarter-turns. Khafre's smooth cap must stay on the same middle structure, even when that structure appears taller from the higher ground. Zoom into an edge where real courses blend into surface detail and check it stays stable during orbit.
- Watch the caravan negotiate the near bend, then inspect the Sphinx enclosure from the reverse bearing. Check that each lead stays slack between its own endpoints and that all hoof contacts are on the track. At second 24 the audible scrape must agree with the visible planted hoof.

## Testing protocol and delivery

1. **Test the actual HTML in local headed Chromium** using Playwright with `headless: false` or a browser MCP connected to that local headed browser. Open the file from disk with networking disabled. Inspect the rendered canvas, failed requests, browser console and shader diagnostics. Resolve startup errors and verify zero external requests.
2. Capture the home shot, a quarter-turn, the reverse side and the two close-ups or action states above. Hide the UI, capture a raised overview, and verify the named surroundings and their relative positions against the site-layout check. Repeat the framing check at desktop and narrow portrait sizes. Exercise drag, zoom, Cinematic, Reset View, both quarter-turns, Snap, the light presets and UI fade/wake. Judge the pixels in the captured frames.
3. Play through the featured action in real time. Compare actual renders one frame before the 96-second wrap, at the opening pose and one frame after. Check the direction and speed of each moving feature, plus the camera and shadows. A temporary deterministic seek is useful for reproducing views. Check the transition in playback as well.
4. Click for sound, observe the named event against its visible trigger, then pause, resume and mute. Check event counts and nonzero analyser output while playing. Listen when audio monitoring is available. Log entries establish event timing only. Claim a visual check passed only after observing it in the headed browser. Mark any unavailable verification as unverified in an HTML comment.

Return only the finished HTML source, from `<!doctype html>` through `</html>`. Inline all code and generate all textures, meshes, reflections and sound. The file must run offline without a build step, CDN, fetched image, font, audio file or model.