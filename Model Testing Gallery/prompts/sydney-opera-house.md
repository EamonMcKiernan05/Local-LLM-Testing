# Sydney Opera House

Create one complete, self-contained HTML file for **Sydney Opera House**, a photorealistic, real-time 3D miniature. Use any rendering library or native browser graphics API. Embed every required runtime, dependency, shader and style in the HTML. Generate the entire world in code. The scene must start playing on its own when opened from disk, with optional camera controls and sound.

## Framing and solid ground

Model the Sydney Opera House and Bennelong Point as a harbour miniature. Open over the water looking diagonally toward the two main performance halls so the shell groups overlap only partly. Include the smaller roof group, the projecting podium, the Monumental Steps and a short run of promenade. Leave enough water around the headland for the outline to read.

- Build the rounded display base as one watertight solid. Join its top, side layers and underside at shared boundary vertices. Model and shade the top according to the real site layout below, with each area of ground cover in its actual position. The warm off-white studio floor is visible only outside the model footprint and receives the plinth’s contact shadow.
- Build the named opening view as a reproducible orthographic isometric shot, about 35° above horizontal. On a wide display let the model fill about three quarters of the available width, or use height as the limiting dimension for tall landmarks. Leave air around the highest point and the entire base at every default orbit angle.

## Real surroundings

Build Bennelong Point as a headland joined to land on the south. Sydney Cove and the Circular Quay approach are on its west side. Farm Cove is on its east side. Put the Royal Botanic Garden at the landward southeast edge, connected to the Opera House Forecourt by the garden entrance. Keep the Monumental Steps between the paved Forecourt and the podium supporting the halls.

Represent the real contrast in ground cover. The podium and waterfront walks are paved. On the garden side, include a section of lawn, branching park paths and mature broad-canopied trees. Curve the continuous harbour water around the northern end from one cove into the other. The eastern and western walks remain on the headland along its seawall.

## Landmark and construction

Derive the roof segments from cuts through a sphere of shared radius. Pair the shell halves around their ridges, vary the cut angles from hall to hall and model their substantial concrete edges. Set recessed amber-toned glass walls beneath the open ends. Use the rib directions to lay chevron-shaped panels of matte cream and glossy white procedural tiles.

- Use one sphere radius and a family of cutting planes to generate the visible shell faces and matched rib lines. Build a distinct raised ridge at each meeting of shell halves. Keep enough thickness at the lower springing points to show how the shell loads descend into the podium, and enough opening below the raised ends to reveal the recessed glazing.

## Setting and physical support

Cut the podium into broad pink-brown steps, add a continuous seawall and put a small work tender alongside the service side of the point. Build the harbour as one fixed, connected mesh beneath the headland and its sea-facing edges. Use depth and surface normals to vary the reflected shell shapes around the seawall.

- Make long continuous stair flights with broad top and bottom landings. Wrap the seawall around the headland and include a slim coping lip, boat cleats and a narrow service landing. Build the tender with an actual hull, fenders, two small fairleads and a deck edge so the mooring lines have clear endpoints.
- Use the same ground or floor heights for the visible geometry, foot contacts and placement of fixtures. Give railings, steps, overhangs and projecting details real thickness and a visible means of support. Finish all sides of anything the orbit reveals.

## Materials and daylight

Use hard, clean Sydney daylight with cool harbour fill. Keep texture visible in the whitest sunlit tiles and let the narrow roof gaps stay dark. One shell should throw a curved shadow onto its neighbour, and the broad podium should look distinctly warmer than either roof or water.

- Lay out roof tiles along the shell's own curved coordinates. Interleave matt cream and glossier white patches so a broad patch of reflected sky reads differently across them. Give the amber glazing a hint of interior structure. Darken the stone in a narrow zone above the water and keep it rougher on drier upper steps.
- Use physically based materials with distinct roughness, metal or dielectric response and texture coordinates fixed to each surface. Render at full display resolution, with antialiasing, linear-light shading and one tone-map and output conversion. Model silhouettes and bevels in geometry. Reserve procedural surface maps for finer relief. Exclude pixelation, dithering and low-poly shading. Prioritise the detail visible at close zoom over a target frame rate.
- Use a sun with a finite angular size, soft sky fill and local contact shadows. Penumbrae widen away from contact points. Changing Local Light must update the light direction, sky, shadows, reflections and any practical fixtures together. Retain detail in the brightest material and the deepest open shade.

## Water, reflections and edges

Use one fixed, connected water object. Keep its world transform fixed and animate the surface in its own coordinates. Render reflections of the actual scene in real time, including moving objects and light changes. Carry the reflective surface right to every meeting with land, stone or a hull. No dark border, uncovered strip, duplicate plane or visible seam.

- Use a reflected harbour view containing the roof groups, underside of the waterfront podium, seawall and moving tender. Transfer wave slope into both reflection sampling and specular response. Keep the water under the visible hull footprint and just inside the seawall, with the hull properly hiding the submerged part.
- Keep the broad sky highlight and the sharper changing outlines of the white shells in the same water material. At both ends of the swell inspect the narrow gap between tender and quay. A clear reflection should still be present all the way to the wall, and the fenders should mask only the water they actually occlude.

## Life and the seamless loop

Over a 16-second swell, sample surface height at the tender's bow and stern to drive its pitch and heave. Attach two slack lines between quay cleats and the boat's moving cleats. Keep the hull outside the seawall, with fenders maintaining clearance even at the peak of a wave.

- Phase the 16-second swell so the tender rises to a prominent crest near second 4. Sample the same waves at bow, stern and the two sides, using them to calculate pitch, roll and heave. Keep the hull rigid. Refit two sagging lines from fixed cleats to moving fairleads and keep a fender between the hull and seawall.
- Derive all animation from one deterministic **96-second master loop**, including the shorter local cycle above. Match position, orientation, velocity and shader phase across the seam. Seed all variation. People and animals move forward along their route, plant their feet where applicable and turn before travelling back. Check the full swept volume of limbs, wings, wheels and moving equipment against nearby objects.

## Original sound

- Write an original 16-second chamber phrase with a bowed, cello-like bass and a high, soft mallet reply. Keep the bow noise and the short mallet attacks distinct. Leave the first strong swell enough space in the score for a quiet sound from the mooring.
- Generate harbour lap, a little rigging noise and a short rubber-on-stone fender rub at the crest. Log `fender_rub` once near second 4 when the fender is under visible compression. Anchor the sound to the service landing and use the swell envelope to control its duration.
- Synthesize the music, ambience and action cues with the Web Audio API. Start silently. On the first click or tap, create or resume a single audio context and start at the current scene phase. Show a small **Click for sound** hint and a mute toggle. Ramp gains on pause and resume, and crossfade looping ambience so the seam is quiet.
- Log audio unlock, music and ambience starts, and the named action cue with its scene time. Schedule each cue once per crossing of its trigger time. Pausing, changing camera modes and resizing must not stack audio voices or replay a cue.

## Camera and UI

- Start **CINEMATIC** at the authored home angle and make one level 360° orbit in 96 seconds, centred on the scene. Drag to orbit with easing, and use wheel or pinch to zoom. Manual input hands control to the viewer. Switching Cinematic off holds the bearing while life in the scene continues.
- Set **Sydney Opera House** in a large, elegant system serif at the lower left, with “Bennelong Point, Sydney” and the hint “Drag to orbit · Scroll to zoom”. Place small **CINEMATIC** and **RESET VIEW** buttons at the lower right. Reset returns to the fixed home shot and original zoom. Keep left/right quarter-turn, **Snap 90°** and **Local Light** controls within reach. Snap relative to the home bearing. Offer Dawn, Midday, Golden Hour and Night, starting in the daylight specified above.
- **Space** pauses or resumes. **R** restores the opening frame and fixed home camera. **H** hides or shows the UI. Fade the UI after about ten idle seconds and wake it on pointer movement, touch or keyboard focus. Let the canvas receive gestures everywhere outside the controls. Fill the browser window and resize the canvas and orthographic projection together.

## Visual acceptance

**Check the site layout.** From above the Forecourt, trace one route toward Circular Quay and the other through the gate into the green Royal Botanic Garden. Then orbit around the point and confirm that Sydney Cove and Farm Cove join beyond its tip. The Opera House must stay attached to the mainland on the south.

Partway through the orbit it should be possible to see daylight between the principal shell groups. At water level the tender's reflection should break up in the swell, while the edges of the Monumental Steps stay perfectly steady.

- At the first quarter-turn, inspect the real gap between the two main groups of roof shells. Zoom into one ridge to see tile direction, rib direction and shell thickness agree. At the reverse bearing the recessed glass ends should reveal the underside of the same shell geometry.
- Hold a low waterside shot through crest and trough. Look at both mooring attachments, the fender and the near hull reflection together. The lines must retain slack without dropping through the deck, and the fender sound should coincide with compression while the wall remains fixed.

## Testing protocol and delivery

1. **Test the actual HTML in local headed Chromium** using Playwright with `headless: false` or a browser MCP connected to that local headed browser. Open the file from disk with networking disabled. Inspect the rendered canvas, failed requests, browser console and shader diagnostics. Resolve startup errors and verify zero external requests.
2. Capture the home shot, a quarter-turn, the reverse side and the two close-ups or action states above. Hide the UI, capture a raised overview, and verify the named surroundings and their relative positions against the site-layout check. Repeat the framing check at desktop and narrow portrait sizes. Exercise drag, zoom, Cinematic, Reset View, both quarter-turns, Snap, the light presets and UI fade/wake. Judge the pixels in the captured frames.
3. Play through the featured action in real time. Compare actual renders one frame before the 96-second wrap, at the opening pose and one frame after. Check the direction and speed of each moving feature, plus the camera and shadows. A temporary deterministic seek is useful for reproducing views. Check the transition in playback as well.
4. Click for sound, observe the named event against its visible trigger, then pause, resume and mute. Check event counts and nonzero analyser output while playing. Listen when audio monitoring is available. Log entries establish event timing only. Claim a visual check passed only after observing it in the headed browser. Mark any unavailable verification as unverified in an HTML comment.

Return only the finished HTML source, from `<!doctype html>` through `</html>`. Inline all code and generate all textures, meshes, reflections and sound. The file must run offline without a build step, CDN, fetched image, font, audio file or model.