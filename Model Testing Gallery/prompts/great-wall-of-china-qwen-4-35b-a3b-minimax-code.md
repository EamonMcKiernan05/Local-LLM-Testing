# Great Wall of China

Create one complete, self-contained HTML file for **Great Wall of China**, a photorealistic, real-time 3D miniature. Use any rendering library or native browser graphics API. Embed every required runtime, dependency, shader and style in the HTML. Generate the entire world in code. The scene must start playing on its own when opened from disk, with optional camera controls and sound.

## Framing and solid ground

Build the Mutianyu section of the Great Wall on a long, forested Beijing ridge. Frame an S-shaped run with three visible stations along the wall. One is the connected, three-tower platform at Zhengguan Terrace, and the other two are separate masonry watchtowers. Start from one side of the ridge so the near wall crosses the lower third of the frame, rises toward the middle tower and turns away along the high ground.

- Build the rounded display base as one watertight solid. Join its top, side layers and underside at shared boundary vertices. Model and shade the top according to the real site layout below, with each area of ground cover in its actual position. The warm off-white studio floor is visible only outside the model footprint and receives the plinth’s contact shadow.
- Build the named opening view as a reproducible orthographic isometric shot, about 35° above horizontal. On a wide display let the model fill about three quarters of the available width, or use height as the limiting dimension for tall landmarks. Leave air around the highest point and the entire base at every default orbit angle.

## Real surroundings

Fix the scene to Mutianyu in Beijing’s Huairou District. Use Zhengguan Terrace as one landmark along the route, recognisable by a larger central tower flanked by two smaller structures on the same platform. Continue the wall over the crest to the next watchtowers. Allow the intervening spans to descend into a saddle and climb again. The tower cluster and the separate watchtowers have different spacing.

Fill the steep slopes on both sides with the dense wooded cover of Mutianyu. In this autumn view mix darker pine and cypress with oak, maple and yellowing chestnut crowns. Leave small patches of exposed rock at the footing and a glimpse of another wooded ridge through the saddle. The only broad level surfaces on the crest should be the built landings.

## Landmark and construction

Generate a continuous ridge first, then sample a centreline following its crest. Construct the two masonry faces and walkway from a shared cross-section. Step the paving on steep runs, keep individual treads level and use a gentle ramp on shallower stretches. Place crenellated parapets on both sides. Keep the watchtowers vertically plumb on level pads and join the walks to real openings in their walls.

- Build transverse sections along the ridge carrying distinct positions for the outer foundation, parapets, drain edge and walkway. Keep tower walls plumb when the terrain steepens. At each entrance align the first paved landing to the arch sill before distributing steps down the slope. Give each firing aperture an inner reveal and guard the floor on both exposed sides.

## Setting and physical support

Shape the towers with battered bases, recessed archways, brick upper rooms and small tiled roofs where appropriate. Expose fractured hill rock and earth on the sides of the slab. Group trees by elevation and slope, leaving a visible strip of wall-footing at exposed bends. Give paths a little width where visitors pass at the towers.

- Map the rocky cut face into the hilltop and let the slope meet each wall footing at its true height. On the closest hillside build gnarly trunks, forked branches and clumps of warm autumn leaves, with rock and fine grass visible between roots. Place larger trees downslope so their crowns clear the battlement walk.
- Use the same ground or floor heights for the visible geometry, foot contacts and placement of fixtures. Give railings, steps, overhangs and projecting details real thickness and a visible means of support. Finish all sides of anything the orbit reveals.

## Materials and daylight

Use autumn morning sun raking across the ridge. Place soft olive, ochre and rust crowns below the grey wall, with the farthest crest cooler and less contrasty. Let actual merlons cast alternating shadows across the level walking surface.

- Put weathering where run-off gathers along mortar beds and at the foot of a merlon. Give worn stair nosings smoother highlights than the vertical risers. Carry the brick courses around the corners of towers, including the jambs, so the masonry does not visibly restart at each face.
- Use physically based materials with distinct roughness, metal or dielectric response and texture coordinates fixed to each surface. Render at full display resolution, with antialiasing, linear-light shading and one tone-map and output conversion. Model silhouettes and bevels in geometry. Reserve procedural surface maps for finer relief. Exclude pixelation, dithering and low-poly shading. Prioritise the detail visible at close zoom over a target frame rate.
- Use a sun with a finite angular size, soft sky fill and local contact shadows. Penumbrae widen away from contact points. Changing Local Light must update the light direction, sky, shadows, reflections and any practical fixtures together. Retain detail in the brightest material and the deepest open shade.

## Life and the seamless loop

A hiker makes a 48-second out-and-back section between two level landings. Plant each foot on the correct tread height, slow into a proper turn on the landing and reverse the stride. A stationary pair on the next tower supplies scale without obstructing the route.

- Set the hiker on the lower landing at the start of the 48-second local loop. Climb facing uphill, plant both feet at the upper landing, pivot through a genuine half turn centred near second 24, then descend facing downhill. Turn again on the lower landing. Set stride length per step and allow a shorter transition stride at each change in tread depth.
- Derive all animation from one deterministic **96-second master loop**, including the shorter local cycle above. Match position, orientation, velocity and shader phase across the seam. Seed all variation. People and animals move forward along their route, plant their feet where applicable and turn before travelling back. Check the full swept volume of limbs, wings, wheels and moving equipment against nearby objects.

## Original sound

- Write an original 16-second phrase from a breathy reed-like tone, a lightly struck wooden bar and a low sustained interval. Space the notes as widely as the ridge towers. Keep their decays short enough to hear the hiker's change of pace.
- Create wind that sounds broad above the forest and narrower at the tower door. Mix a dry stone footfall at each planted step. Add one soft pack-strap knock as the hiker settles on the high landing and log `upper_landing` once per local circuit.
- Synthesize the music, ambience and action cues with the Web Audio API. Start silently. On the first click or tap, create or resume a single audio context and start at the current scene phase. Show a small **Click for sound** hint and a mute toggle. Ramp gains on pause and resume, and crossfade looping ambience so the seam is quiet.
- Log audio unlock, music and ambience starts, and the named action cue with its scene time. Schedule each cue once per crossing of its trigger time. Pausing, changing camera modes and resizing must not stack audio voices or replay a cue.

## Camera and UI

- Start **CINEMATIC** at the authored home angle and make one level 360° orbit in 96 seconds, centred on the scene. Drag to orbit with easing, and use wheel or pinch to zoom. Manual input hands control to the viewer. Switching Cinematic off holds the bearing while life in the scene continues.
- Set **Great Wall of China** in a large, elegant system serif at the lower left, with “Mutianyu, Beijing” and the hint “Drag to orbit · Scroll to zoom”. Place small **CINEMATIC** and **RESET VIEW** buttons at the lower right. Reset returns to the fixed home shot and original zoom. Keep left/right quarter-turn, **Snap 90°** and **Local Light** controls within reach. Snap relative to the home bearing. Offer Dawn, Midday, Golden Hour and Night, starting in the daylight specified above.
- **Space** pauses or resumes. **R** restores the opening frame and fixed home camera. **H** hides or shows the UI. Fade the UI after about ten idle seconds and wake it on pointer movement, touch or keyboard focus. Let the canvas receive gestures everywhere outside the controls. Fill the browser window and resize the canvas and orthographic projection together.

## Visual acceptance

**Check the site layout.** Orbit broadside to identify the saddle and the three-part Zhengguan structure, then inspect the reverse slope. The path and parapets should follow the ridge in both directions, with mature trees visibly descending into the valley on both sides.

At the reverse view, the wall should still visibly rest on the ridge, with no daylight underneath the foundations. Look through the middle tower's lower opening to see the path continuing on the far side.

- Follow the near parapet through a tower entrance in a close, oblique shot. Its walkway must meet the sill without a lip that blocks the hiker, the arch must have depth and the steps must remain horizontal even on the steepest run. Look from the valley side for daylight under the footing.
- Watch the turn at second 24 from the flank and again after a 90° change of bearing. Check the planted pivot, the new facing direction on descent and the first foot clearing the stair nosing. The landing knock must coincide with arrival on level stone.

## Testing protocol and delivery

1. **Test the actual HTML in local headed Chromium** using Playwright with `headless: false` or a browser MCP connected to that local headed browser. Open the file from disk with networking disabled. Inspect the rendered canvas, failed requests, browser console and shader diagnostics. Resolve startup errors and verify zero external requests.
2. Capture the home shot, a quarter-turn, the reverse side and the two close-ups or action states above. Hide the UI, capture a raised overview, and verify the named surroundings and their relative positions against the site-layout check. Repeat the framing check at desktop and narrow portrait sizes. Exercise drag, zoom, Cinematic, Reset View, both quarter-turns, Snap, the light presets and UI fade/wake. Judge the pixels in the captured frames.
3. Play through the featured action in real time. Compare actual renders one frame before the 96-second wrap, at the opening pose and one frame after. Check the direction and speed of each moving feature, plus the camera and shadows. A temporary deterministic seek is useful for reproducing views. Check the transition in playback as well.
4. Click for sound, observe the named event against its visible trigger, then pause, resume and mute. Check event counts and nonzero analyser output while playing. Listen when audio monitoring is available. Log entries establish event timing only. Claim a visual check passed only after observing it in the headed browser. Mark any unavailable verification as unverified in an HTML comment.

Return only the finished HTML source, from `&lt;!doctype html&gt;` through `&lt;/html&gt;`. Inline all code and generate all textures, meshes, reflections and sound. The file must run offline without a build step, CDN, fetched image, font, audio file or model.