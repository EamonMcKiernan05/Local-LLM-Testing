# Snow Globe Shop

Create one complete, self-contained HTML file rendering **Snow Globe Shop** as a photorealistic, real-time 3D miniature in daylight. Open on the fixed composition described below. Build the entire scene in code. Use the suggested dimensions as modelling targets and keep proportions, material scale and clearances consistent from every angle.

## Furnish the scene

Build a shop that sells and repairs mechanical snow globes. The red cable car is inside the only filled showpiece. Empty glass domes climb up one green cabinet, unfinished bases fill the other, and a packing bench by the window explains where the finished globes go.

Build all six groups below as part of the miniature. In the fixed opening shot, show the first five in overlapping foreground, middle-distance and background layers. Give each a recognisable silhouette. Use the last group to furnish the reverse side seen during the orbit. Place the dominant subject and the largest piece in each group before adding material effects. Have every group in place on the first fully rendered frame. Keep the named fittings, stock and loose objects physically present when seen from the side. If the build budget gets tight, simplify repeated meshes and instance stock while retaining the different silhouettes and occupied surfaces.

- **Customer counter end.** Place a tiered felt display riser, a wooden box for a winding key, a folded illustrated catalogue, a brass price-card holder, and a square of dark velvet beneath a spare base. Expose the velvet's turned edge and open the key box toward the aisle. Leave the foreground of the main globe open for an uninterrupted optical view.

- **Winding and fitting tray.** Include three differently shaped clockwork keys, a shallow tray of tiny gear frames, a rubber base gasket, a brass winding arbor in a wooden block, and a polished test bell under a felt cover. Seat the parts in individual depressions near the shopkeeper's hand. The winding arbor matches the visible fitting on the hero base.

- **Glass stock cabinet.** Model a tall pear-shaped empty dome, a shallow bell jar, a rack of round replacement bulbs, a slotted shelf of dark sealing collars, and a padded two-hand glass carrier. Vary the silhouettes and give every empty dome its own seat. Keep these dry and clear, distinct from the one sealed liquid showpiece.

- **Miniature-maker's bench.** Build a partly assembled pylon on a jig, a tray of tiny fir trees, a little red cabin body on blocks, an angled magnifying lens, and a drawer of miniature scenic bases. Set the row of unpainted pylons against dark green so the crossbars read. Echo the finished hero globe contents only in these dry, stationary workshop parts.

- **Packing window.** Show a stack of fitted presentation boxes, a roll of tissue paper, a divider of cardboard collars, a parcel scale, and a hanging collection tag on braided string. Open one box to show its shaped collar and the room available for a finished globe. Put the scale near the sunlit window and the tissue in the darker cabinet return.

- **Behind the shopkeeper.** Include a drawer tower for movement spares, a rack of turned wooden base blanks, a soft bench brush in a pocket, a short stepladder on rails, and a narrow door into the stockroom. Leave the door ajar on a furnished stock shelf. Let the orbital view reveal stepped bases and drawer pulls repeated in the outer reflection on the main globe.

**Evidence of use.** Match a nick in the little spare pylon jig to the outline of the installed pylon and stamp a simple cable-car emblem on the packaging sleeve. Leave a spare brass base with its threaded collar exposed so the viewer can see how a dome would seat. Fill only the hero globe. Ground any supporting figures or parked equipment at their actual contact points. Keep additional activity within the original closed loop.

## Fixed camera and composition

Build a compact, two-wall shop with green cabinetry and an oak counter. Give the middle of the frame to a single large snow globe showing a red cable car above a white hillside. A shopkeeper winding its base and a shelf of empty replacement domes make the scale unmistakable.

Use a slightly elevated long-lens view across the counter. Give the hero globe roughly one quarter of the image height and keep the shopkeeper's face outside its brightest reflection. Frame the cutaway as one complete miniature. Give exposed floors and walls thickness. Keep the narrow surround outside the built scene. Compose for 16:9 and preserve the full shot when the window is resized.

Use a two-wall shop with a counter-height oak surface and a hero globe about 22 cm in diameter, large enough in the frame to see its cable car. Place empty replacement domes on green shelves behind it, with different rim widths and profiles. Leave the winding key clear of the shopkeeper's sleeve. Give the viewer a dark background patch behind the red cabin.

Use a long-lens perspective with roughly 20–27° vertical field of view. Move the camera back until the entire miniature fits. Keep the specified downward viewing angle independent of the lens angle. Start near 18° above the countertop and tune the distance to retain the stated globe size. Compose the full 16:9 picture first. On a narrow screen reserve the missing aspect space outside the populated 16:9 composition. Keep the same sightline, contact points and cut edges visible.

Fit the populated footprint close to the opening frame, roughly 82–90% of its limiting dimension at 16:9, with a narrow border outside the set. Hold the prescribed camera angle and the subject’s apparent size. Bring adjacent scenery inward, step down tall foreground props, or place the next bay through a real opening if all the stock initially forces a wider lens. Reserve clear space for the specified action, sightline and paths. Group the perimeter stock at multiple heights. Give storage racks side panels, intermediate shelves and occupied lower levels. Keep daylight strong enough to distinguish their contents. Use instanced meshes and varied profiles for repeated stock while preserving the six distinct groups.

## Geometry, supports and surroundings

Form the hero globe from a glass shell with an actual rim, a dark gasket and a turned brass base. Enclose one continuous, stationary liquid volume inside the shell. Seat both in the gasket. Populate the interior with generated fir trees, crushed-looking snow and two cable pylons. Vary the profiles of the empty glass domes on the shelf.

Evaluate the front and back intersections of the hero sphere or use a thickness-aware transmission pass. Keep the exterior reflection independent of the cable car moving inside. Keep all visible liquid in one fixed, connected mesh or volume. Put surface effects on that object and keep its boundary sealed against the enclosing geometry, with zero visible gaps at the edges or across the water itself.

Seat a thick glass rim and a continuous liquid volume in the same dark gasket. Use a turned brass base wider than the neck. Model the tiny cabin with a roof, two window openings and a hanger riding a gently sagging cable above the white slope. Keep the model landscape, pylons and trees fixed to the interior mounting plate.

## Materials and surface detail

Reveal the lathe direction on the brass foot and rubbed highlights around the key. Put a finer surface finish on the hero dome than the spare glass behind it. Give the hillside a granular snow texture fixed to the terrain. Leave all snow particles settled so the tiny cabin remains easy to follow.

Resolve nearby optical layers in physical order along the ray. Record a front hit and an exit distance where thickness matters. Use the distances inside each medium for absorption and the surface orientation for reflection or transmission. Resolve foreground opaque pieces before compositing background layers. Give edges and seals real cross-sections. From the reverse side of the orbit, inspect a grazing boundary and a face-on one in the same paused frame. Keeping the front reflection independent of the contents makes the transition through a curved housing much more convincing. Keep distinct face IDs or entry/exit intervals for the transparent layers. A backface needed for transmission should not also create a second opaque silhouette or apply absorption twice.

## Water and its boundaries

Construct the liquid as one watertight volume held at a fixed transform inside the glass, sealed beneath the bulb rim at the gasket. The liquid boundary and the inner glass form one optical interface. Integrate the thickness once at that boundary. Keep glass, brass and gasket geometrically distinct and keep model terrain immersed. Inspect the complete equator and base seat from both sides for a bright air ring, doubled refraction or a split through the cabin.

## Daylight and reflections

Let midmorning sun from a tall shop window draw the same narrow mullion on glass, brass and polished oak, with a different highlight width on each. Use a procedural rendering of the shop as the reflection source. Leave the front of the hero globe bright enough to see its little red car.

Use actual shop geometry as the source of the outer reflection. Refract interior sightlines across air, glass and liquid so the side view compresses and shifts the little landscape. Position the strongest window mullion above one cabin extreme to keep the red car visible through its entire trip.

Work in linear light. Give the sun a finite angular size and use the stated openings, roof or outdoor sky to shape the daylight. Where direct sun is specified, let shadow edges sharpen near their caster and widen with distance. Use restrained contact darkening only at real joins. Match the generated outside world in reflections to the direction and colour of the actual daylight. Lock exposure and white balance for the full loop and orbit, then tone-map once for display.

## Motion, contacts and timing

In a 16-second cycle the cable car makes an out-and-back crossing on a shallow sagging cable. Lift and settle the shopkeeper's winding hand through a short arc on the base. Keep the snow settled so the moving red car remains visible through the glass.

Over 16 s move the hanger along the cable out and back, stopping just short of the pylon structure at both ends. Keep the cabin hanging beneath its support despite a change in cable tangent. Oscillate the winding hand through its short keyed motion and keep the globe, liquid boundary and grounded snow completely still.

Compute entry and exit along the view ray to bound the liquid absorption distance. Include the landscape as a nearer hit inside the volume so a front-facing cabin is seen through less liquid than the snowbank behind it.

Lay the tiny carrying cable between its actual pylon saddles, then measure a usable range that ends before either pylon. Solve a closed out-and-back distance function on that open span with zero velocity at reversal. Let the hanger follow the cable contact and the cabin hang below it under gravity. Keep a visible clearance between the cabin roof and the cable. The curved dome distorts the apparent speed near its edges, so verify roof and hanger clearance in the actual model coordinates as well as in the refracted image.

Use a single deterministic elapsed-time source. Evaluate the action with u = (elapsed modulo 16) / 16. Bind transforms, deformation, material phase and event timing to that value. Evaluate each pose directly or replay a precomputed periodic solution. Pausing or throttling the tab must not introduce integration drift. At the wrap, match both pose and velocity, including child transforms and shader normals. An endpoint reached at nonzero speed continues into the next frame without an extra hold.

## Three frames to design around

- 0 s — locate the red cabin near its first pylon and the winding key at rest under a hand.
- 8 s — the cabin reaches the far pylon while the glass reflection remains independent of its position.
- 16 s — the cabin, cable hanger and winding pose return over the undisturbed snowy slope.

## Camera, cinematic mode and controls

The orbit should expose the winding key and allow a grazing look at the gasket and layers at the sphere's edge. From the far side, reflections of green cabinets should replace the shop window where geometry dictates. Keep the globe approximately one quarter of image height in the opening shot.

Start playback immediately in the saved fixed view. Hold the camera perfectly still until a deliberate camera input. **C / Cinematic** starts a slow 360° orbit around the entire miniature, taking exactly 32 seconds, or two 16-second action loops. Use a stable up vector and a camera phase independent of the wrapped action phase. Keep the complete moving envelope in frame. Start the orbit from the current view with smooth easing, and restore the exact saved composition when Cinematic is switched off.

A deliberate drag or scroll enters manual inspection. Orbit about the same subject and clamp zoom before the near plane cuts the foreground. Return to a steady view on release. **Space** pauses or resumes scene and cinematic time together. **R / Reset View** restores time zero, the opening lens, the saved pose and fixed-camera playback. Treat a wall that obscures the back view as a removable cutaway. Fade the obstructing panel while keeping its daylight occlusion stable. Retain the subject geometry, supporting props and their shadows through the fade.

Put small **CINEMATIC** and **RESET VIEW** controls in the lower right, with keyboard equivalents and a discreet “Click for sound” hint. Fade the controls after about ten seconds of inactivity and wake them on pointer movement or keyboard focus. Keep the title in the browser tab and the picture clear of captions. Let only actual buttons consume pointer events.

## Original sound

Write a gentle original music-box-like motif without copying a known tune. Give the base a very quiet ratchet only on visible winding strokes and add low shop ambience. The interior cabin is sealed inside the dome, so keep it from sounding like a full-size cableway.

Generate the score, ambience and effects with Web Audio oscillators, filtered seeded noise and shaped gain envelopes. Start or resume the AudioContext on the first click or tap and join the current scene phase. Place local action cues at the part making the sound and use the rendered camera orientation for stereo position. Fit the complete musical phrase into the 16 s action loop using whole bars. Repeat that score twice during each cinematic circuit. Crossfade noise beds at their boundary. Pause or reset the audio transport with the scene, allow a short gain ramp to prevent clicks, and do not create a second set of voices after a reset. Log sound activation and timestamped action cues once per actual event, never once per animation frame.

## Rendered checks

**Opening-frame check.** At thumbnail size identify the hero globe, rack of empty domes and window packing bench. At full size match the small spare red cabin to the one travelling inside the glass. The outer reflection should include the new shelving while the one liquid volume remains sealed.

Capture the fixed opening frame with the interface faded, before using zoom or Cinematic. At a 480 × 270 thumbnail, identify the subject and the two supporting shapes named in the check above. At 1280 × 720 verify that at least three specified objects from each of the first five groups can be picked out in that same shot. During the orbit, check all five items in each of the six groups, their contact with the set, and their clearance from the animated subject. If an area reads as bare flooring, a blank wall or a closed box when its furnishings should be visible, re-stage the pieces, open the shelving or improve the daylight, then render and inspect the fixed shot again.

When the car reaches a pylon, its hanger should remain attached to the cable and the cabin should clear the hillside. The reflected shop window should bend across the globe while straight shelf uprights remain visible outside its silhouette.

Pause at each pylon, then compare hanger contact, hillside clearance and complete liquid coverage at the rim from two angles. Trace a single shelf upright from the open room into the globe's silhouette and inspect its refracted shift. The outer mullion reflection should remain steady as the tiny cabin moves.

You must test the actual rendered HTML in **local headed Chromium**, using browser MCP or Playwright with a visible browser. Open the file directly from disk. Disable network access before reload and watch for page errors, missing resources, shader compile failures and WebGL errors. Wait for a painted frame. Inspect the composition at 1280 × 720 and at a portrait size such as 390 × 844. Verify the original shot stays still while the subject moves, all important shapes fit, and a foreground control never obscures the action after fading.

Inspect the three reference states above and watch a complete 16 s action cycle. Compare fixed-camera renders at 0 and 16 s under identical conditions, then inspect one frame on either side of the seam to catch a repeated frame, velocity jump or flickering surface. A paused test clock may expose exact times to the browser tools. Run **Cinematic** for its full 32 s circuit, inspect the back quarter and check that it passes the starting azimuth once. Exercise pause/resume, a manual inspection, Cinematic exit and Reset View. After the first click, check event logs against the visible actions and make sure a second click does not start a duplicate soundtrack. Correct visible failures and repeat the affected check. Claim only checks actually observed.

## Single-file HTML delivery

Draw everything in code, including reflections, environment, textures, markings, geometry, light and sound. You may use any rendering library or native browser graphics API, with the complete runtime, shaders, styles and dependencies embedded in the delivered HTML. Generate all visual and audio assets at runtime from code. Exclude CDNs, URL imports, network fetches, downloaded fonts and prebuilt images, HDRIs, models or recordings, including base64 copies. Keep procedurally generated detail repeatable with a fixed seed. Render at antialiased display resolution with a full-window canvas. Keep materials continuous on resize and exclude pixelation, dithering filters, watermarks and postprocessing that obscures the miniature.

Deliver only the complete, offline HTML source beginning with `<!doctype html>` and ending with `</html>`, with zero startup console errors.