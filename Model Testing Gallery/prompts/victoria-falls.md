# Victoria Falls

Create one complete, self-contained HTML file for **Victoria Falls**, a photorealistic, real-time 3D miniature. Use any rendering library or native browser graphics API. Embed every required runtime, dependency, shader and style in the HTML. Generate the entire world in code. The scene must start playing on its own when opened from disk, with optional camera controls and sound.

## Framing and solid ground

Build a miniature of Mosi-oa-Tunya, Victoria Falls, on the Zambia–Zimbabwe border. Look diagonally along the main curtain with the broad upper Zambezi approaching from behind, a narrow basalt chasm immediately below and a strip of rainforest on the opposite rim. Give the rounded slab a deep cut face so the drop is visible even from the back.

- Build the rounded display base as one watertight solid. Join its top, side layers and underside at shared boundary vertices. Model and shade the top according to the real site layout below, with each area of ground cover in its actual position. The warm off-white studio floor is visible only outside the model footprint and receives the plinth’s contact shadow.
- Build the named opening view as a reproducible orthographic isometric shot, about 35° above horizontal. On a wide display let the model fill about three quarters of the available width, or use height as the limiting dimension for tall landmarks. Leave air around the highest point and the entire base at every default orbit angle.

## Real surroundings

Use the actual Zambezi landscape. Above the falls the river is broad and studded with vegetated islands. At the western Zimbabwean end, Cataract Island separates the Devil’s Cataract from the Main Falls. Further along the lip, Livingstone Island interrupts the curtain before the Eastern Cataract on the Zambian side. Give those breaks in the falls their own landforms.

Make the First Gorge a narrow transverse basalt cleft immediately opposite the cliff of falling water. Set the lookout path and spray-fed rainforest on the facing rim. Channel the water below the falls along the gorge to its restricted outlet. Beyond the immediate wet strip, grade into drier woodland. Leave the famous railway bridge downstream beyond this first-gorge crop.

## Landmark and construction

Define the river lip, gorge floor and opposing cliff from related cross-sections. Run dark vertical fractures down the rock, break the rim around vegetated islets and shape an outlet that turns into a side gorge. Include a tiny lookout and path along safe, dry ground on the opposite rim. Keep the lower river at the foot of the falls in the same physical scene.

- Generate the shelf, rounded fall lip and wet face below from the same set of river cross-sections. Give the opposing basalt wall vertical fracture planes with broken ledges and small pockets of shadow. Make the downstream outlet turn visibly into the next gorge so the lower pool has somewhere to drain.

## Setting and physical support

Build all water as one fixed, connected indexed mesh. Share vertices between the upstream river, rounded lip, vertical sheet, plunge pool and outlet. Follow the flow with continuous texture coordinates. Use the islet geometry to occlude parts of that sheet, and extend the water edges under the terrain. Keep foam and broken white streaks on the water material.

- Place the lookout behind a rail rooted on dry rock and lead its path under rainforest canopy. Give the closest trees buttressed roots, forked overhead limbs and hanging leaf clusters. Mist may hide parts of the view, but leave an open interval through the canopy and plume where upper river, lip and plunge pool can be seen together.
- Use the same ground or floor heights for the visible geometry, foot contacts and placement of fixtures. Give railings, steps, overhangs and projecting details real thickness and a visible means of support. Finish all sides of anything the orbit reveals.

## Materials and daylight

Use midmorning sunlight and a soft, bright plume that picks up the green of the rainforest in its shadow. Generate mist as a depth-faded volume of vapour above the impact zone. Preserve a clear section of basalt and falling water beside it so the height remains legible.

- Keep dry basalt rough and charcoal-grey, with richer colour and a tighter highlight within the spray zone. Build the curtain from continuous refracting and foaming water, with lighter air entrained in the sheet. Make the airborne mist a soft volume whose density falls off around its sides, leaving fragments of dark wall visible behind it.
- Use physically based materials with distinct roughness, metal or dielectric response and texture coordinates fixed to each surface. Render at full display resolution, with antialiasing, linear-light shading and one tone-map and output conversion. Model silhouettes and bevels in geometry. Reserve procedural surface maps for finer relief. Exclude pixelation, dithering and low-poly shading. Prioritise the detail visible at close zoom over a target frame rate.
- Use a sun with a finite angular size, soft sky fill and local contact shadows. Penumbrae widen away from contact points. Changing Local Light must update the light direction, sky, shadows, reflections and any practical fixtures together. Retain detail in the brightest material and the deepest open shade.

## Water, reflections and edges

Use one fixed, connected water object. Keep its world transform fixed and animate the surface in its own coordinates. Render reflections of the actual scene in real time, including moving objects and light changes. Carry the reflective surface right to every meeting with land, stone or a hull. No dark border, uncovered strip, duplicate plane or visible seam.

- Use shared vertex indices along the joins from upstream reach to curved lip, vertical curtain, pool and outlet. Build the surface frame from each strip's tangent and normal. Use live reflected views on the calmer reaches and a procedural capture of the actual gorge, sky and mist for the steep curtain. Blend by slope so the upright sheet never reflects an upside-down horizontal pool.
- Keep the wet rock, islets and projecting ledges opaque where they occlude water. Foam, aeration and stream streaks belong in the water shader. Airborne vapour can occupy a separate mist volume. Inspect the notch along the lip with fog density low enough to see the geometric join and then again at the final mist setting.

## Life and the seamless loop

Over 24 seconds move several periodic bands of smooth upstream ripples into faster vertical streaks and slower swirls at the bottom. Advect the shading through the lip without a phase jump. Keep the mesh transform fixed, the foam anchored to the impact area and the observers stationary.

- Use the 24-second flow field to carry a brighter tongue of water over one recognisable notch. Time it to strike the impact zone near second 8, broadening the local foam and lifting the mist a moment later. Keep foam and aeration attached to the flowing surface. The watchers hold their positions on the dry overlook.
- Derive all animation from one deterministic **96-second master loop**, including the shorter local cycle above. Match position, orientation, velocity and shader phase across the seam. Seed all variation. People and animals move forward along their route, plant their feet where applicable and turn before travelling back. Check the full swept volume of limbs, wings, wheels and moving equipment against nearby objects.

## Original sound

- Compose an original, quiet 24-second piece from low resonant wooden tones and a very soft high harmonic. Give it long rests and place its pitches away from the thickest part of the water roar. The swell in the music should settle well before the next flow cycle.
- Build the broad waterfall roar from overlapping low, middle and high filtered noise, locating the low body at the plunge and high spray at the lip. Bring up a short low surge when the bright tongue hits and log `plunge_surge` at second 8. The continuous noise bed must survive the wrap smoothly.
- Synthesize the music, ambience and action cues with the Web Audio API. Start silently. On the first click or tap, create or resume a single audio context and start at the current scene phase. Show a small **Click for sound** hint and a mute toggle. Ramp gains on pause and resume, and crossfade looping ambience so the seam is quiet.
- Log audio unlock, music and ambience starts, and the named action cue with its scene time. Schedule each cue once per crossing of its trigger time. Pausing, changing camera modes and resizing must not stack audio voices or replay a cue.

## Camera and UI

- Start **CINEMATIC** at the authored home angle and make one level 360° orbit in 96 seconds, centred on the scene. Drag to orbit with easing, and use wheel or pinch to zoom. Manual input hands control to the viewer. Switching Cinematic off holds the bearing while life in the scene continues.
- Set **Victoria Falls** in a large, elegant system serif at the lower left, with “Zambezi River, Zambia and Zimbabwe” and the hint “Drag to orbit · Scroll to zoom”. Place small **CINEMATIC** and **RESET VIEW** buttons at the lower right. Reset returns to the fixed home shot and original zoom. Keep left/right quarter-turn, **Snap 90°** and **Local Light** controls within reach. Snap relative to the home bearing. Offer Dawn, Midday, Golden Hour and Night, starting in the daylight specified above.
- **Space** pauses or resumes. **R** restores the opening frame and fixed home camera. **H** hides or shows the UI. Fade the UI after about ten idle seconds and wake it on pointer movement, touch or keyboard focus. Let the canvas receive gestures everywhere outside the controls. Fill the browser window and resize the canvas and orthographic projection together.

## Visual acceptance

**Check the site layout.** In a raised view, trace the broad upstream river past the islands, over the separated curtains and into a single narrow gorge. In the side view, find the wet forest and lookout on the opposite rim. The water should leave the cropped gorge in the proper channel without opening onto a broad lake.

Inspect from a grazing angle along the rim. It should be possible to follow one streak visually as it rolls over the edge and enters the mist. Neither a bright seam nor a slit of background should be visible between the river and the falling sheet.

- At an oblique low camera bearing, follow the bright tongue from the upper reach across the lip and down to the pool. Inspect the same notch at second 8 and just after it. Check the surge log, the foam widening and the slight mist delay against the actual screenshots.
- Turn through the opposite half of the orbit and freeze where the curtain passes in front of dark basalt. Look for background leaking through the mesh, a straight reflection cutoff across the lip or a rectangular edge on the mist. The dry lookout rail should remain in front of the plume when geometry puts it there.

## Testing protocol and delivery

1. **Test the actual HTML in local headed Chromium** using Playwright with `headless: false` or a browser MCP connected to that local headed browser. Open the file from disk with networking disabled. Inspect the rendered canvas, failed requests, browser console and shader diagnostics. Resolve startup errors and verify zero external requests.
2. Capture the home shot, a quarter-turn, the reverse side and the two close-ups or action states above. Hide the UI, capture a raised overview, and verify the named surroundings and their relative positions against the site-layout check. Repeat the framing check at desktop and narrow portrait sizes. Exercise drag, zoom, Cinematic, Reset View, both quarter-turns, Snap, the light presets and UI fade/wake. Judge the pixels in the captured frames.
3. Play through the featured action in real time. Compare actual renders one frame before the 96-second wrap, at the opening pose and one frame after. Check the direction and speed of each moving feature, plus the camera and shadows. A temporary deterministic seek is useful for reproducing views. Check the transition in playback as well.
4. Click for sound, observe the named event against its visible trigger, then pause, resume and mute. Check event counts and nonzero analyser output while playing. Listen when audio monitoring is available. Log entries establish event timing only. Claim a visual check passed only after observing it in the headed browser. Mark any unavailable verification as unverified in an HTML comment.

Return only the finished HTML source, from `<!doctype html>` through `</html>`. Inline all code and generate all textures, meshes, reflections and sound. The file must run offline without a build step, CDN, fetched image, font, audio file or model.