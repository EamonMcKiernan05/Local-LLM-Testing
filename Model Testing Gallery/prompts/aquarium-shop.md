# Aquarium Shop

Create one complete, self-contained HTML file rendering **Aquarium Shop** as a photorealistic, real-time 3D miniature in daylight. Open on the fixed composition described below. Build the entire scene in code. Use the suggested dimensions as modelling targets and keep proportions, material scale and clearances consistent from every angle.

## Fixed camera and composition

Frame a daylight aquarium shop around one long display tank at counter height. Look through the front and a little through its short end. Put a shopkeeper beyond the far glass, a bag of gravel on the floor and an empty shipping carton under the stand. Leave the middle of the tank visually open.

Use a long-lens view 20° above the tank rim. Keep an unobstructed view through both the front face and the top surface. Frame the cutaway as one complete miniature. Give exposed floors and walls thickness and leave a quiet surround beyond them. Compose for 16:9 and preserve the full shot when the window is resized.

Use a 1.5 m display tank roughly 0.5 m deep on a steel stand. Occupy the left and right thirds with unequal slate shelves, leaving an open sand channel in the middle. The shopkeeper stands behind the far pane. Place a striped card on the back wall with one end extending past the tank, so the unbroken and refracted parts of a stripe can be compared in the same image.

Use a long-lens perspective with roughly 20–27° vertical field of view. Move the camera back until the entire miniature fits. Keep the specified downward viewing angle independent of the lens angle. Compose the full 16:9 picture first. On a narrow screen extend the quiet surround or reserve the missing aspect space. Keep the same sightline, contact points and cut edges visible.

## Geometry, supports and surroundings

Build the display with mitred glass edges, silicone seams, a black upper rim and one fixed, connected water volume meeting the inside walls and gravel continuously. Shape the gravel bed with a shallow dip between two slate shelters. Use local water depth to vary absorption and provide just enough ripple displacement to disturb highlights.

Handle the transition from air to glass to water without duplicate coincident boundaries. Depth-sort the far scene, fish and near glass so the slate correctly hides passing fish. Keep all visible liquid in one fixed, connected mesh or volume. Put surface effects on that object and keep its boundary sealed against the enclosing geometry, with zero visible gaps at the edges or across the water itself.

Mitre the visible front corners, model the dark silicone as narrow fillets and seat the lower panes on a mat. Keep the undulating upper water boundary joined to the inner walls, with the ripple amplitude approaching zero next to the silicone. Build each fish from a tapered body with a caudal peduncle, thin tail and paired fins, so it reads in profile as well as head-on.

## Materials and surface detail

Use fine pale gravel with larger chips caught at the slate toes. Let silver scale highlights turn with the flank and diminish toward the belly. Give only the air-side glass occasional wipe streaks. A grazing view through the end pane should turn greener with path length while the front remains legible.

Resolve nearby optical layers in physical order along the ray. Record a front hit and an exit distance where thickness matters. Use the distances inside each medium for absorption and the surface orientation for reflection or transmission. Resolve foreground opaque pieces before compositing background layers. Give edges and seals real cross-sections. From the reverse side of the orbit, inspect a grazing boundary and a face-on one in the same paused frame. Keeping the front reflection independent of the contents makes the transition through a curved housing much more convincing. Keep distinct face IDs or entry/exit intervals for the transparent layers. A backface needed for transmission should not also create a second opaque silhouette or apply absorption twice.

## Water and its boundaries

Use one closed water volume with a shared upper edge loop all the way into the silicone. Keep its transform fixed. The sloping gravel and submerged slate extend into the volume, and opaque stone wins the depth test. Evaluate the liquid path separately from glass thickness. When an actual corner is hidden by the rim, coverage must still extend behind it. Inspect grazing and face-on shots for a dry top strip, doubled interface or a diagonal cutting through the fish.

## Daylight and reflections

Bring soft midday light through a frosted skylight and a narrower shaft of direct sun through the clear shop window. Throw restrained moving caustics from that shaft onto the pale underwater gravel, fading them beneath the shelters. The front glass should reflect the room most strongly near its side edges and still show the fish from across the shop.

Draw the caustic response from the animated water gradients and the window's footprint. Make it narrow on bright sand, weak under a slight overhang and absent in deep shade. Reflect the shop on the air-side glass and keep the waterline and refracted gravel separately readable.

Work in linear light. Give the sun a finite angular size and use the stated openings, roof or outdoor sky to shape the daylight. Where direct sun is specified, let shadow edges sharpen near their caster and widen with distance. Use restrained contact darkening only at real joins. Match the generated outside world in reflections to the direction and colour of the actual daylight. Lock exposure and white balance for the full loop and orbit, then tone-map once for display.

## Motion, contacts and timing

Animate a small group of silver fish on separate closed 16-second paths through the centre opening. Offset their timing, bank gently into bends, and taper each tail wave toward the head. Check the full body envelope against glass, slate, gravel and neighbouring fish.

Give the fish separate arc-length paths through the opening, with different elevations and phase offsets. Reserve at least a body length in the tighter passing lane. Drive tail and pectoral fins from whole cycles per lap, bank into turns and pass behind the slate with the entire trailing fin clear. Vary visible speed through curvature without changing lap duration.

For a ray of length d inside the liquid, scale each linear RGB channel by exp(−a·d), choosing the attenuation coefficient a per channel. Count only the part of the ray inside the tank and use the same dry-wall stripes in every view.

Measure each swim path by cumulative arc length and close it with matching tangents. Give the head a stable orientation from that curve, allow limited banking and propagate tail motion along the spine with rising amplitude toward the tail. Check the swept nose, outer fin and tail tip against the slate and all six tank boundaries. Phase the neighbouring fish so their actual body envelopes avoid each other through the overlap in projection. A fish seen through two interfaces still casts and receives shadows in its true underwater position.

Use a single deterministic elapsed-time source. Evaluate the action with u = (elapsed modulo 16) / 16. Bind transforms, deformation, material phase and event timing to that value. Evaluate each pose directly or replay a precomputed periodic solution. Pausing or throttling the tab must not introduce integration drift. At the wrap, match both pose and velocity, including child transforms and shader normals. An endpoint reached at nonzero speed continues into the next frame without an extra hold.

## Three frames to design around

- 0 s — a lead fish enters the pale channel between the slate shelves, with a second one offset in depth.
- Around 6 s — place the lead fish partly behind the nearer shelf. Its tail is still visible outside the occluder.
- Around 12 s — see a different fish through the end glass, with the reference wall stripe continuing into open air.

## Camera, cinematic mode and controls

Keep a clear top-surface wedge in the opening shot. In the orbit, expose the end pane before moving toward the shopkeeper's side. At the end-on view the two slate shelves should overlap in depth and a fish should still have a visible way around the nearer one.

Start playback immediately in the saved fixed view. Hold the camera perfectly still until a deliberate camera input. **C / Cinematic** starts a slow 360° orbit around the entire miniature, taking exactly 32 seconds, or two 16-second action loops. Use a stable up vector and a camera phase independent of the wrapped action phase. Keep the complete moving envelope in frame. Start the orbit from the current view with smooth easing, and restore the exact saved composition when Cinematic is switched off.

A deliberate drag or scroll enters manual inspection. Orbit about the same subject and clamp zoom before the near plane cuts the foreground. Return to a steady view on release. **Space** pauses or resumes scene and cinematic time together. **R / Reset View** restores time zero, the opening lens, the saved pose and fixed-camera playback. Treat a wall that obscures the back view as a removable cutaway. Fade the obstructing panel while keeping its daylight occlusion stable. Retain the subject geometry, supporting props and their shadows through the fade.

Put small **CINEMATIC** and **RESET VIEW** controls in the lower right, with keyboard equivalents and a discreet “Click for sound” hint. Fade the controls after about ten seconds of inactivity and wake them on pointer movement or keyboard focus. Keep the title in the browser tab and the picture clear of captions. Let only actual buttons consume pointer events.

## Original sound

Use a quiet plucked melody, a low tonal filter hum below the counter and a little surface agitation localised near the return. Filter these sounds softly. The fish make no rhythmic swimming sound. Keep the shopkeeper still and the room acoustics intimate.

Generate the score, ambience and effects with Web Audio oscillators, filtered seeded noise and shaped gain envelopes. Start or resume the AudioContext on the first click or tap and join the current scene phase. Place local action cues at the part making the sound and use the rendered camera orientation for stereo position. Fit the complete musical phrase into the 16 s action loop using whole bars. Repeat that score twice during each cinematic circuit. Crossfade noise beds at their boundary. Pause or reset the audio transport with the scene, allow a short gain ramp to prevent clicks, and do not create a second set of voices after a reset. Log sound activation and timestamped action cues once per actual event, never once per animation frame.

## Rendered checks

A fish passing behind the near slate should disappear convincingly and return to view on the other side. Stripes on the far wall must bend only when viewed through the tank. Keep the water surface sealed into every corner throughout.

Pause with a fish partly hidden by slate. Look through the front and the short end without advancing time. Check the silhouette against the same stone, the stripe's displacement at the glass boundary and the seal at all four top corners. The carton under the stand should be visible through air only.

You must test the actual rendered HTML in **local headed Chromium**, using browser MCP or Playwright with a visible browser. Open the file directly from disk. Disable network access before reload and watch for page errors, missing resources, shader compile failures and WebGL errors. Wait for a painted frame. Inspect the composition at 1280 × 720 and at a portrait size such as 390 × 844. Verify the original shot stays still while the subject moves, all important shapes fit, and a foreground control never obscures the action after fading.

Inspect the three reference states above and watch a complete 16 s action cycle. Compare fixed-camera renders at 0 and 16 s under identical conditions, then inspect one frame on either side of the seam to catch a repeated frame, velocity jump or flickering surface. A paused test clock may expose exact times to the browser tools. Run **Cinematic** for its full 32 s circuit, inspect the back quarter and check that it passes the starting azimuth once. Exercise pause/resume, a manual inspection, Cinematic exit and Reset View. After the first click, check event logs against the visible actions and make sure a second click does not start a duplicate soundtrack. Correct visible failures and repeat the affected check. Claim only checks actually observed.

## Single-file HTML delivery

Draw everything in code, including reflections, environment, textures, markings, geometry, light and sound. You may use any rendering library or native browser graphics API, with the complete runtime, shaders, styles and dependencies embedded in the delivered HTML. Generate all visual and audio assets at runtime from code. Exclude CDNs, URL imports, network fetches, downloaded fonts and prebuilt images, HDRIs, models or recordings, including base64 copies. Keep procedurally generated detail repeatable with a fixed seed. Render at antialiased display resolution with a full-window canvas. Keep materials continuous on resize and exclude pixelation, dithering filters, watermarks and postprocessing that obscures the miniature.

Deliver only the complete, offline HTML source beginning with `<!doctype html>` and ending with `</html>`, with zero startup console errors.