# Parthenon

Create one complete, self-contained HTML file for **Parthenon**, a photorealistic, real-time 3D miniature. Use any rendering library or native browser graphics API. Embed every required runtime, dependency, shader and style in the HTML. Generate the entire world in code. The scene must start playing on its own when opened from disk, with optional camera controls and sound.

## Framing and solid ground

Build the Parthenon on a slice of the Athenian Acropolis. Open above its northwest corner and show a short end, a long flank and the fall of the limestone plateau. Place the smaller Erechtheion to the north as a separate building so the Parthenon dominates the hill without being the only thing on it.

- Build the rounded display base as one watertight solid. Join its top, side layers and underside at shared boundary vertices. Model and shade the top according to the real site layout below, with each area of ground cover in its actual position. The warm off-white studio floor is visible only outside the model footprint and receives the plinth’s contact shadow.
- Build the named opening view as a reproducible orthographic isometric shot, about 35° above horizontal. On a wide display let the model fill about three quarters of the available width, or use height as the limiting dimension for tall landmarks. Leave air around the highest point and the entire base at every default orbit angle.

## Real surroundings

Use the bare, uneven limestone summit of the Athenian Acropolis. The Parthenon sits on the higher southern part of the summit. Place the Erechtheion on the lower ground to its north and the olive tree by the Pandroseion at the Erechtheion’s west side. Mark the western arrival at the Propylaia and give the path from the gateway to the temples a slight climb over the rock.

Show worn stone underfoot, exposed limestone, archaeological blocks and the retaining wall at the plateau edge. Restrict the more continuous tree cover to the slopes below. Give the western approach, the Caryatid porch and the isolated olive visible gaps between them so the actual terrain explains why the buildings sit at different levels.

## Landmark and construction

Lay out the original Doric perimeter on an eight-by-seventeen column grid, sharing the four corner positions. Use that grid to decide where surviving columns, missing elements and fallen blocks belong. Shape the columns from stacked, fluted drums with slight entasis. Support the remaining architraves on real capitals. Leave the roof open, the pediments incomplete and areas of the interior visible.

- Generate one corner-aware perimeter plan before building shafts, capitals and lintels. Cut longitudinal flutes into the drum profiles and carry their register through successive drums, with a little joint relief. Separate the echinus and square abacus. Use real geometry behind surviving pediment fragments so their broken edges have a front, a back and an underside.

## Setting and physical support

Give the three-step platform a clean outline. Add a compact south-facing porch with sculpted standing figures to the Erechtheion. Use separate pathways, rope posts and sparse olive trees at the edge of the rock. The rocky cut face should continue into the topography on which the masonry sits.

- Run the stylobate steps around the surviving footprint. Pin the Erechtheion porch figures to their plinths and the porch beam above them. Place fallen blocks in small groups with one side bearing on rock or another block. Let worn routes through the plateau flatten locally into walking surfaces, with the ropes hanging between posts outside those routes.
- Use the same ground or floor heights for the visible geometry, foot contacts and placement of fixtures. Give railings, steps, overhangs and projecting details real thickness and a visible means of support. Finish all sides of anything the orbit reveals.

## Materials and daylight

Use strong, clear Attic morning light. Keep sunlit marble softly ivory, with cooler grey in the flutes and warmer weathering at broken surfaces. Put broad, slow material variation in object coordinates so an individual drum holds its marks throughout the orbit.

- Use fine crystalline highlights on Pentelic marble, softened on exposed edges and rougher on fractures. Keep the replacement-like pale patches and older honey tones at the scale of individual blocks. Model the closest olive with a twisted trunk and the pale undersides of leaves so its crown changes value as the camera moves.
- Use physically based materials with distinct roughness, metal or dielectric response and texture coordinates fixed to each surface. Render at full display resolution, with antialiasing, linear-light shading and one tone-map and output conversion. Model silhouettes and bevels in geometry. Reserve procedural surface maps for finer relief. Exclude pixelation, dithering and low-poly shading. Prioritise the detail visible at close zoom over a target frame rate.
- Use a sun with a finite angular size, soft sky fill and local contact shadows. Penumbrae widen away from contact points. Changing Local Light must update the light direction, sky, shadows, reflections and any practical fixtures together. Retain detail in the brightest material and the deepest open shade.

## Life and the seamless loop

In 24 seconds a guide raises a folded site plan, points along one long flank and lowers it. Keep the guide and group behind the path barrier. Pin both map corners to the hands and limit elbow travel so the nearest visitor remains clear.

- In the 24-second gesture, lift the plan from seconds 2–6, unfold one flap, point along the colonnade from 8–12 and refold it before second 22. Hold one corner with the left hand and pinch the opposite corner between the right thumb and middle finger so the right index finger can point. Bend the sheet along its crease. The guide's shoes remain planted behind the rope.
- Derive all animation from one deterministic **96-second master loop**, including the shorter local cycle above. Match position, orientation, velocity and shader phase across the seam. Seed all variation. People and animals move forward along their route, plant their feet where applicable and turn before travelling back. Check the full swept volume of limbs, wings, wheels and moving equipment against nearby objects.

## Original sound

- Write an original, spare 12-second exchange between a gently plucked string voice and a low breathy pipe timbre. Give the notes clean attacks and a gradual decay. Let the final note die back into open-air ambience before the phrase repeats.
- Use light wind over the plateau and restrained olive-leaf rustle near the path. Make a short filtered-paper sound as the creased flap comes open. Log `map_unfold` at second 6 of the guide's movement and keep the rustle spatially attached to that hand.
- Synthesize the music, ambience and action cues with the Web Audio API. Start silently. On the first click or tap, create or resume a single audio context and start at the current scene phase. Show a small **Click for sound** hint and a mute toggle. Ramp gains on pause and resume, and crossfade looping ambience so the seam is quiet.
- Log audio unlock, music and ambience starts, and the named action cue with its scene time. Schedule each cue once per crossing of its trigger time. Pausing, changing camera modes and resizing must not stack audio voices or replay a cue.

## Camera and UI

- Start **CINEMATIC** at the authored home angle and make one level 360° orbit in 96 seconds, centred on the scene. Drag to orbit with easing, and use wheel or pinch to zoom. Manual input hands control to the viewer. Switching Cinematic off holds the bearing while life in the scene continues.
- Set **Parthenon** in a large, elegant system serif at the lower left, with “Acropolis, Athens” and the hint “Drag to orbit · Scroll to zoom”. Place small **CINEMATIC** and **RESET VIEW** buttons at the lower right. Reset returns to the fixed home shot and original zoom. Keep left/right quarter-turn, **Snap 90°** and **Local Light** controls within reach. Snap relative to the home bearing. Offer Dawn, Midday, Golden Hour and Night, starting in the daylight specified above.
- **Space** pauses or resumes. **R** restores the opening frame and fixed home camera. **H** hides or shows the UI. Fade the UI after about ten idle seconds and wake it on pointer movement, touch or keyboard focus. Let the canvas receive gestures everywhere outside the controls. Fill the browser window and resize the canvas and orthographic projection together.

## Visual acceptance

**Check the site layout.** Look from the western entrance toward the two temples. Find the olive beside the Erechtheion, then orbit to the edge and distinguish the rocky summit from the greener slope below. The paving and the limestone should visibly meet the Parthenon steps.

At a shallow side angle, the gaps between fluted columns should give a succession of views through to the inner walls. No column should double at a corner, and an unsupported gap in the entablature must stay genuinely open from the rear.

- Pause above a short end, then compare it with a long-side view. Check the shared corner position once, the flute continuity across several drum joints and the visible break where the entablature is absent. The sky should remain visible through that gap in both views.
- In a close rendered view of the guide, compare the lifted, pointing and folded poses. Check that both corners of the sheet follow their actual supports and that the open sheet casts a moving shadow. With audio on, confirm a single unfolding event during that visible transition.

## Testing protocol and delivery

1. **Test the actual HTML in local headed Chromium** using Playwright with `headless: false` or a browser MCP connected to that local headed browser. Open the file from disk with networking disabled. Inspect the rendered canvas, failed requests, browser console and shader diagnostics. Resolve startup errors and verify zero external requests.
2. Capture the home shot, a quarter-turn, the reverse side and the two close-ups or action states above. Hide the UI, capture a raised overview, and verify the named surroundings and their relative positions against the site-layout check. Repeat the framing check at desktop and narrow portrait sizes. Exercise drag, zoom, Cinematic, Reset View, both quarter-turns, Snap, the light presets and UI fade/wake. Judge the pixels in the captured frames.
3. Play through the featured action in real time. Compare actual renders one frame before the 96-second wrap, at the opening pose and one frame after. Check the direction and speed of each moving feature, plus the camera and shadows. A temporary deterministic seek is useful for reproducing views. Check the transition in playback as well.
4. Click for sound, observe the named event against its visible trigger, then pause, resume and mute. Check event counts and nonzero analyser output while playing. Listen when audio monitoring is available. Log entries establish event timing only. Claim a visual check passed only after observing it in the headed browser. Mark any unavailable verification as unverified in an HTML comment.

Return only the finished HTML source, from `<!doctype html>` through `</html>`. Inline all code and generate all textures, meshes, reflections and sound. The file must run offline without a build step, CDN, fetched image, font, audio file or model.