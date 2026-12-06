# Colosseum

Create one complete, self-contained HTML file for **Colosseum**, a photorealistic, real-time 3D miniature. Use any rendering library or native browser graphics API. Embed every required runtime, dependency, shader and style in the HTML. Generate the entire world in code. The scene must start playing on its own when opened from disk, with optional camera controls and sound.

## Framing and solid ground

Show the Colosseum in Rome as a roofless amphitheatre on a warm travertine-and-earth display tile. Open high over the lower southern side so the exposed arena substructure sits in front of the taller surviving northern wall. Put the smaller Arch of Constantine in the southwest portion of the scene, with open ground between the monuments.

- Build the rounded display base as one watertight solid. Join its top, side layers and underside at shared boundary vertices. Model and shade the top according to the real site layout below, with each area of ground cover in its actual position. The warm off-white studio floor is visible only outside the model footprint and receives the plinth’s contact shadow.
- Build the named opening view as a reproducible orthographic isometric shot, about 35° above horizontal. On a wide display let the model fill about three quarters of the available width, or use height as the limiting dimension for tall landmarks. Leave air around the highest point and the entire base at every default orbit angle.

## Real surroundings

Ground the amphitheatre in the Piazza del Colosseo, with a paved apron following its elliptical perimeter. Put the Arch of Constantine southwest of the amphitheatre, with open walking space between the two. At their junction indicate the low archaeological remains of the Meta Sudans. Let the Via Sacra lead away toward the Forum and the terrain climb toward the Palatine on the western side of the crop.

Separate the broad public paving from the lower archaeological ground, grass patches and umbrella pines along the rising edge. Keep the Meta Sudans as foundation-level remains in this modern scene. The Via dei Fori Imperiali approach meets the amphitheatre area from the northwest. Terminate that street cleanly at the edge of the miniature.

## Landmark and construction

Generate the arena, seating and facade from separate concentric ellipses. Distribute radial bays around those curves and cut genuine openings for the arcades. Stack three arched orders and a solid-windowed attic on the intact northern sector. On the south side expose inner rings, broken radial walls and stepped seating where the outer shell is missing. Give each broken end an irregular masonry cross-section.

- Use a common angular layout for the aisle walls, entrance bays and seating. Align arch spring points with the tops of their piers and turn each vault into the gallery behind it. Build a representative bay from piers, wedge stones, a projecting cornice and an engaged column before repeating it along the ellipse. Give the attic its own wall thickness and recessed windows.

## Setting and physical support

Build the hypogeum as sunken rectangular passages with narrow room divisions, plus a small area of reconstructed arena decking at one end. Beside the amphitheatre, model the triumphal arch with one large central passage and two smaller flanking openings. Pin umbrella pines and a few low fences to the outer paths.

- Where the outer shell ends, expose distinct layers of pale dressed stone, rough core and radial brickwork. Step the seating down into the arena, leaving a supported lip at the edge of the surviving deck. Sink the underground passages below that level. A visitor on a walkway should have a floor beneath both feet and a railing between them and the excavated spaces.
- Use the same ground or floor heights for the visible geometry, foot contacts and placement of fixtures. Give railings, steps, overhangs and projecting details real thickness and a visible means of support. Finish all sides of anything the orbit reveals.

## Materials and daylight

Use Rome's late-afternoon daylight, warm on the outer stone and cooler inside the galleries. Let a broken arch cast a recognisable half-shadow across the tier below. Instance wedge stones around the most visible arches and vary travertine tone in broad patches, reserving tiny pits for close zoom.

- Lightly bevel the travertine blocks and break the colour by quarry-like patches across several stones. Use finer, redder joint lines on the exposed brick and a rougher aggregate in the broken ends. Give the umbrella pines real spreading branches beneath flattened crowns so patches of sunlight remain visible between their branch shadows.
- Use physically based materials with distinct roughness, metal or dielectric response and texture coordinates fixed to each surface. Render at full display resolution, with antialiasing, linear-light shading and one tone-map and output conversion. Model silhouettes and bevels in geometry. Reserve procedural surface maps for finer relief. Exclude pixelation, dithering and low-poly shading. Prioritise the detail visible at close zoom over a target frame rate.
- Use a sun with a finite angular size, soft sky fill and local contact shadows. Penumbrae widen away from contact points. Changing Local Light must update the light direction, sky, shadows, reflections and any practical fixtures together. Retain detail in the brightest material and the deepest open shade.

## Life and the seamless loop

Give two visitors a 32-second circuit around a short fenced viewing area by the Arch of Constantine. Offset their phases and hold their feet on the paving. Visitors inside the amphitheatre can remain still, standing on supported walkways above the passages.

- Use one 32-second circuit for the two walkers with a fixed phase offset. When the nearer walker crosses from gravel onto the pale paving at second 8, shorten that stride slightly at the kerb. Round the far end with planted turns, and let neither route cut a corner of the fence. Keep the stationary interior figures separate from this circuit.
- Derive all animation from one deterministic **96-second master loop**, including the shorter local cycle above. Match position, orientation, velocity and shader phase across the seam. Seed all variation. People and animals move forward along their route, plant their feet where applicable and turn before travelling back. Check the full swept volume of limbs, wings, wheels and moving equipment against nearby objects.

## Original sound

- Build an original 16-second phrase from a dry nylon-string pluck and two sustained, low bowed tones. Let the open plaza sound airy. Send a little of the short transients to a procedurally generated early reflection from the amphitheatre wall.
- Layer distant city air with quiet sole sounds at alternating foot plants. Switch the near walker's footstep from gravel crunch to a harder tap at the visible paving joint. Log `paving_step` once on that first tap at second 8 of the walk. Keep the background pedestrians quieter.
- Synthesize the music, ambience and action cues with the Web Audio API. Start silently. On the first click or tap, create or resume a single audio context and start at the current scene phase. Show a small **Click for sound** hint and a mute toggle. Ramp gains on pause and resume, and crossfade looping ambience so the seam is quiet.
- Log audio unlock, music and ambience starts, and the named action cue with its scene time. Schedule each cue once per crossing of its trigger time. Pausing, changing camera modes and resizing must not stack audio voices or replay a cue.

## Camera and UI

- Start **CINEMATIC** at the authored home angle and make one level 360° orbit in 96 seconds, centred on the scene. Drag to orbit with easing, and use wheel or pinch to zoom. Manual input hands control to the viewer. Switching Cinematic off holds the bearing while life in the scene continues.
- Set **Colosseum** in a large, elegant system serif at the lower left, with “Rome, Italy” and the hint “Drag to orbit · Scroll to zoom”. Place small **CINEMATIC** and **RESET VIEW** buttons at the lower right. Reset returns to the fixed home shot and original zoom. Keep left/right quarter-turn, **Snap 90°** and **Local Light** controls within reach. Snap relative to the home bearing. Offer Dawn, Midday, Golden Hour and Night, starting in the daylight specified above.
- **Space** pauses or resumes. **R** restores the opening frame and fixed home camera. **H** hides or shows the UI. Fade the UI after about ten idle seconds and wake it on pointer movement, touch or keyboard focus. Let the canvas receive gestures everywhere outside the controls. Fill the browser window and resize the canvas and orthographic projection together.

## Visual acceptance

**Check the site layout.** Rotate to the southwest and find the triumphal arch, the low fountain footprint and the paved gap before the ellipse. Turn toward the Forum side and trace the route into the sloping archaeological landscape. An uninterrupted lawn or a reconstructed spraying fountain would give the wrong site.

From the south, individual underground corridors should read across the arena floor. From the north, the tall outer ring should hide much of that interior. The two views should follow naturally from a single, fully modelled building.

- Render the southern view, turn 180° and compare the two real frames. The interior passages should dominate the first view and disappear behind the high northern shell in the second. Zoom just inside one arch's sightline and verify the far edge of its vault has depth.
- Watch the nearer visitor cross the paving joint. The harder footfall should coincide with the supporting foot landing on stone, and neither ankle should drop into the kerb. In an oblique arena view, verify that the reconstructed deck casts a shadow into the passages below.

## Testing protocol and delivery

1. **Test the actual HTML in local headed Chromium** using Playwright with `headless: false` or a browser MCP connected to that local headed browser. Open the file from disk with networking disabled. Inspect the rendered canvas, failed requests, browser console and shader diagnostics. Resolve startup errors and verify zero external requests.
2. Capture the home shot, a quarter-turn, the reverse side and the two close-ups or action states above. Hide the UI, capture a raised overview, and verify the named surroundings and their relative positions against the site-layout check. Repeat the framing check at desktop and narrow portrait sizes. Exercise drag, zoom, Cinematic, Reset View, both quarter-turns, Snap, the light presets and UI fade/wake. Judge the pixels in the captured frames.
3. Play through the featured action in real time. Compare actual renders one frame before the 96-second wrap, at the opening pose and one frame after. Check the direction and speed of each moving feature, plus the camera and shadows. A temporary deterministic seek is useful for reproducing views. Check the transition in playback as well.
4. Click for sound, observe the named event against its visible trigger, then pause, resume and mute. Check event counts and nonzero analyser output while playing. Listen when audio monitoring is available. Log entries establish event timing only. Claim a visual check passed only after observing it in the headed browser. Mark any unavailable verification as unverified in an HTML comment.

Return only the finished HTML source, from `<!doctype html>` through `</html>`. Inline all code and generate all textures, meshes, reflections and sound. The file must run offline without a build step, CDN, fetched image, font, audio file or model.