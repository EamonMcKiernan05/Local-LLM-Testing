# Taj Mahal

Create one complete, self-contained HTML file for **Taj Mahal**, a photorealistic, real-time 3D miniature. Use any rendering library or native browser graphics API. Embed every required runtime, dependency, shader and style in the HTML. Generate the entire world in code. The scene must start playing on its own when opened from disk, with optional camera controls and sound.

## Framing and solid ground

Make a miniature of the Taj Mahal in Agra, opening just east of the garden axis and looking north to the mausoleum. The reflecting channel should lead from the front edge of the tile to the white-marble building. Frame all four corner minarets and both red-sandstone companion buildings, with the mosque on the west and its counterpart on the east.

- Build the rounded display base as one watertight solid. Join its top, side layers and underside at shared boundary vertices. Model and shade the top according to the real site layout below, with each area of ground cover in its actual position. The warm off-white studio floor is visible only outside the model footprint and receives the plinth’s contact shadow.
- Build the named opening view as a reproducible orthographic isometric shot, about 35° above horizontal. On a wide display let the model fill about three quarters of the available width, or use height as the limiting dimension for tall landmarks. Leave air around the highest point and the entire base at every default orbit angle.

## Real surroundings

Set the mausoleum at the north end of its walled garden, directly above the Yamuna. Include a narrow but unmistakable length of the broad river below the rear red-sandstone riverfront terrace. On the south side lay out the charbagh as four garden quarters divided by intersecting walks. Keep the long axial water channel, rows of cypresses and raised white-marble tank at the central crossing. The formal garden approaches the tomb from the south.

Distinguish the lower riverbank, the high red terrace retaining wall, the raised white platform and the flatter garden level. Place the red mosque west of the tomb and its balancing guest building east. Where the full garden length is compressed, keep the square tank separate from the straight channel segments and leave the river entirely beyond the back wall.

## Landmark and construction

Build the tomb on a square raised platform. Give the chamber block clipped corners, deep arched recesses on the four principal faces, a necked drum, a bulbous dome with a finial and four smaller domed kiosks. Turn each minaret from a tapered profile, with balcony rings and its own domed crown. The corner towers must stand independently of the chamber block.

- Generate the main dome from a revolved section with a swelling lower curve, a pinched neck at the finial and a clean junction with its drum. Carry the central portal back into the building as a vaulted recess. Use the same axis for each minaret's shaft, balcony soffits and kiosk roof. Give the four smaller domes enough space to reveal their drums from a diagonal view.

## Setting and physical support

Use close-set cypresses, clipped lawns and red paths to define the garden's cross-axis. Retain the central crossing and its raised tank as well as the axial channel and a strip of the Yamuna behind the terrace. Fit each part of the fixed water mesh beneath its own coping or natural bank. Generate the reflected tomb and minarets from the model itself.

- Set the sandstone paths slightly above the planted beds. Run the stone edging continuously up to the platform steps. Shape cypresses with a tapering leader, branching masses and fine outer sprays, and vary spacing only enough to keep their formal rows. Break a few sightlines between branches so the far building remains visible past the garden.
- Use the same ground or floor heights for the visible geometry, foot contacts and placement of fixtures. Give railings, steps, overhangs and projecting details real thickness and a visible means of support. Finish all sides of anything the orbit reveals.

## Materials and daylight

Use clear early daylight from the east. Warm the lit marble subtly and let the west-facing recesses fall into a cool lavender-grey. Keep the mosque roofs, garden paths and water distinct. Draw dark inlay along selected arch borders in local surface coordinates and filter it down at distant zoom.

- Give white marble a soft, broad reflection, faint mineral veining and a small amount of diffuse light through thin edges. Set the dark inlay flush with the face of the portal. Use a wider, drier highlight on red sandstone and a sharper one on the worn coping where visitors rest their hands.
- Use physically based materials with distinct roughness, metal or dielectric response and texture coordinates fixed to each surface. Render at full display resolution, with antialiasing, linear-light shading and one tone-map and output conversion. Model silhouettes and bevels in geometry. Reserve procedural surface maps for finer relief. Exclude pixelation, dithering and low-poly shading. Prioritise the detail visible at close zoom over a target frame rate.
- Use a sun with a finite angular size, soft sky fill and local contact shadows. Penumbrae widen away from contact points. Changing Local Light must update the light direction, sky, shadows, reflections and any practical fixtures together. Retain detail in the brightest material and the deepest open shade.

## Water, reflections and edges

Use one fixed, connected water object. Keep its world transform fixed and animate the surface in its own coordinates. Render reflections of the actual scene in real time, including moving objects and light changes. Carry the reflective surface right to every meeting with land, stone or a hull. No dark border, uncovered strip, duplicate plane or visible seam.

- Compute a live reflection of the garden, dome, finial, minarets, sky and any lit fixtures as seen from the reflected eye. Use the real camera projection and a surface clip plane, with overscan so the reflected scene covers the last pixels under the coping. Extend the reflective patch of each garden basin beneath its coping, using that basin’s actual water height.
- Use a low-amplitude normal perturbation to bend parts of the image of a minaret while the real minaret stays straight. Maintain reflection coverage at both near corners and the far end even at maximum allowed zoom. Verify this in the calm phase and again as a ripple reaches the edge.

- Use one fixed water object for the axial garden channels, raised central tank and lower Yamuna. Give each visible patch its correct elevation and shoreline. Hide mesh connections below opaque ground and inside the base. The rear terrace must fully separate the formal garden water from the river in every rendered view.
- Keep the original bubbler in the front axial channel. Give the garden tank and channel calm reflected architecture and the river a broader, slower flow with a subdued reflection of the red terrace. Inspect each edge at its actual wet bank or coping, including the height change from the river to the elevated garden.

## Life and the seamless loop

During a 16-second loop, small rings from a submerged bubbler spread across the channel and decay before reaching the coping. Move normals and reflection distortion on the same water object. A visitor stands on a dry viewing platform taking a photograph, keeping the axis and water clear.

- Place a small submerged outlet below the waterline. Start a family of rings at second 4 of the 16-second cycle, send each one outward from that point and let its amplitude fall smoothly to zero. Size the rings to the small outlet and the handspan of a person beside the channel. The photographer raises a small camera to frame the finial and holds position on the dry stone.
- Derive all animation from one deterministic **96-second master loop**, including the shorter local cycle above. Match position, orientation, velocity and shader phase across the seam. Seed all variation. People and animals move forward along their route, plant their feet where applicable and turn before travelling back. Check the full swept volume of limbs, wings, wheels and moving equipment against nearby objects.

## Original sound

- Compose an original 16-second phrase from an airy flute-like oscillator and a low sympathetic-string drone. Let a soft plucked answer enter after the flute. Use staggered envelopes and leave space around the bubbler sound, with the drone settling back onto the opening harmony.
- Create a quiet garden bed from filtered air and sparse distant bird notes. Add a tiny, pitched water pop at the outlet when the first ring begins. Log `bubbler_pulse` at second 4 of each ripple cycle and place the sound at the same coordinates as the ring centre.
- Synthesize the music, ambience and action cues with the Web Audio API. Start silently. On the first click or tap, create or resume a single audio context and start at the current scene phase. Show a small **Click for sound** hint and a mute toggle. Ramp gains on pause and resume, and crossfade looping ambience so the seam is quiet.
- Log audio unlock, music and ambience starts, and the named action cue with its scene time. Schedule each cue once per crossing of its trigger time. Pausing, changing camera modes and resizing must not stack audio voices or replay a cue.

## Camera and UI

- Start **CINEMATIC** at the authored home angle and make one level 360° orbit in 96 seconds, centred on the scene. Drag to orbit with easing, and use wheel or pinch to zoom. Manual input hands control to the viewer. Switching Cinematic off holds the bearing while life in the scene continues.
- Set **Taj Mahal** in a large, elegant system serif at the lower left, with “Agra, India” and the hint “Drag to orbit · Scroll to zoom”. Place small **CINEMATIC** and **RESET VIEW** buttons at the lower right. Reset returns to the fixed home shot and original zoom. Keep left/right quarter-turn, **Snap 90°** and **Local Light** controls within reach. Snap relative to the home bearing. Offer Dawn, Midday, Golden Hour and Night, starting in the daylight specified above.
- **Space** pauses or resumes. **R** restores the opening frame and fixed home camera. **H** hides or shows the UI. Fade the UI after about ten idle seconds and wake it on pointer movement, touch or keyboard focus. Let the canvas receive gestures everywhere outside the controls. Fill the browser window and resize the canvas and orthographic projection together.

## Visual acceptance

**Check the site layout.** Capture the garden-facing shot and its 180° reverse. In the first, find the long channel, central raised tank, cypress rows and four planted quarters. In the reverse, look down from the rear terrace to the Yamuna. The river and reflecting channel must occupy opposite sides of the mausoleum.

At the opening angle the reflected finial should sit on the same projected axis as the real one. At a quarter-turn the recesses should show depth, and the rear pair of minarets should separate cleanly from the dome without changing their real positions.

- With the authored shot held, check the finial and its reflection under the same alignment guide. Turn 90° and check the changing reflection of a minaret against the coping. Run the ripple from its first ring to its decay and inspect all four water edges for a dark strip or a change of material.
- Look past the first row of cypresses at a companion building, then reset and check the east-west pairing. Observe the photographer's feet through the gesture. At the instant of the logged outlet event, the visible ring should start over the outlet and travel across the reflected dome.

## Testing protocol and delivery

1. **Test the actual HTML in local headed Chromium** using Playwright with `headless: false` or a browser MCP connected to that local headed browser. Open the file from disk with networking disabled. Inspect the rendered canvas, failed requests, browser console and shader diagnostics. Resolve startup errors and verify zero external requests.
2. Capture the home shot, a quarter-turn, the reverse side and the two close-ups or action states above. Hide the UI, capture a raised overview, and verify the named surroundings and their relative positions against the site-layout check. Repeat the framing check at desktop and narrow portrait sizes. Exercise drag, zoom, Cinematic, Reset View, both quarter-turns, Snap, the light presets and UI fade/wake. Judge the pixels in the captured frames.
3. Play through the featured action in real time. Compare actual renders one frame before the 96-second wrap, at the opening pose and one frame after. Check the direction and speed of each moving feature, plus the camera and shadows. A temporary deterministic seek is useful for reproducing views. Check the transition in playback as well.
4. Click for sound, observe the named event against its visible trigger, then pause, resume and mute. Check event counts and nonzero analyser output while playing. Listen when audio monitoring is available. Log entries establish event timing only. Claim a visual check passed only after observing it in the headed browser. Mark any unavailable verification as unverified in an HTML comment.

Return only the finished HTML source, from `<!doctype html>` through `</html>`. Inline all code and generate all textures, meshes, reflections and sound. The file must run offline without a build step, CDN, fetched image, font, audio file or model.