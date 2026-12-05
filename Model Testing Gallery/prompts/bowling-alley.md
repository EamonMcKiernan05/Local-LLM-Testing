# Bowling Alley

Create one complete, self-contained HTML file rendering **Bowling Alley** as a photorealistic, real-time 3D miniature in daylight. Open on the fixed composition described below. Build the entire scene in code. Use the suggested dimensions as modelling targets and keep proportions, material scale and clearances consistent from every angle.

## Fixed camera and composition

Show the end pair of lanes in a small seaside bowling alley during morning maintenance. Cut away the wall nearest the pin deck and expose the mechanism above one set of pins. Look down the lane at a shallow diagonal so boards, pins, sweep bar and an attendant behind the guard each have their own silhouette.

Use a long-lens shot about 22° above the lane and offset from its centreline. Keep enough of the wall cut away to see the bar at both ends of its travel. Frame the cutaway as one complete miniature. Give exposed floors and walls thickness and leave a quiet surround beyond them. Compose for 16:9 and preserve the full shot when the window is resized.

Show the last several metres of two lanes. Give the working pin deck a shallow pit behind it and room above for the pin rack. Keep the neighbouring lane quiet. Put a service stool, a disconnected scoring lead and a folded maintenance cloth behind the guard. Let one long board joint lead the eye straight under the sweep to the pale circular spots.

Use a long-lens perspective with roughly 20–27° vertical field of view. Move the camera back until the entire miniature fits. Keep the specified downward viewing angle independent of the lens angle. Compose the full 16:9 picture first. On a narrow screen extend the quiet surround or reserve the missing aspect space. Keep the same sightline, contact points and cut edges visible.

## Geometry, supports and surroundings

Generate lengthwise maple boards with staggered joints, dark gutters with curved bottoms, moulded white pins with red neck bands, and a suspended sweep with guided side links. Add a few shoe scuffs to the approach area and a narrower polished track along the central boards.

Compute the sweep's reflected position in the actual lane plane. Attenuate that reflection with a procedural oil-pattern mask running along the boards.

Set ten pins in four triangular rows and support each neck in visible rack fingers. The sweep beam rides on paired side links outside the gutters. Model gutter lips below board level and cut a recess at the pit end for the bar's rearward travel. Make the service deck thick enough to carry its fasteners.

## Materials and surface detail

Use a tight glossy band down oiled maple and soften it toward the dry outside boards. Give the pins a clear lacquer coat over ivory material. Nick the paint on the bottom lip of the sweep where it is most likely to make contact. Keep the pit backing dark and coarse.

Build reflections from the generated surroundings so the opening, dark furniture and neighbouring forms remain recognisable in a shiny surface. Let the broader material roughness determine the width of the reflected shape. A polished curved face should carry a distorted version of its surroundings with the distortion changing continuously around the silhouette. A rough neighbour should carry a broader, dimmer version of the same light. Never attach an illustrated white highlight to the base colour. Check that chips, scratches and grain stay registered while the reflected room changes under the orbit. Try a narrow perceptual roughness of 0.12–0.25 for a polished region and a substantially broader lobe on a worn neighbour. Judge both using the same reflected opening and fixed exposure.

## Daylight and reflections

Let high side windows put broken daylight across the lane. Each window should make a long, slightly blurred floor reflection that fragments over the dry edge boards. Use white ceiling bounce to reveal the linkage under the pinsetter and keep its metal housing readable.

Reflect windows and the underside of the sweep from the lane plane. Make the nearest pin spots visible through the reflected window band. Mask overhead light at the raised rack so the cutaway still feels like an enclosed machine and the neck grips are visible.

Work in linear light. Give the sun a finite angular size and use the stated openings, roof or outdoor sky to shape the daylight. Where direct sun is specified, let shadow edges sharpen near their caster and widen with distance. Use restrained contact darkening only at real joins. Match the generated outside world in reflections to the direction and colour of the actual daylight. Lock exposure and white balance for the full loop and orbit, then tone-map once for display.

## Motion, contacts and timing

Show a maintenance sweep with the ten pins held safely above deck in the raised rack. Over 12 seconds lower the bar ahead of the pin spots, slide it back across the empty deck, lift it, and return it forward overhead. Use rounded changes of speed at the four corners.

Divide the 12 s cycle into lowering, rearward travel, lifting and overhead return. Use smooth joins at each direction change. Choose the rear turnaround from the pit edge and the lift height from the lowest raised pin. The visible carriage brackets should follow the same motion as the crossbar, with no motion in the neighbouring mechanism.

Use a reflected copy of the view mirrored across the actual lane elevation or equivalent ray intersections. The beam's reflected height should converge with its real height in projection as the bar lowers close to the deck.

Build a little working skeleton before dressing the joints. Give every pin a centre, an axis and a parent transform in model units. Evaluate the driving coordinate first, then the dependent links, then hands, sleeves and flexible covers. Use one consistent solution branch at a reversal. Compare fixed lengths at both limits and at two intermediate angles. A link can be the right length in the end poses and still cut through its frame halfway. Size the collision envelope to include the head of a pin, a turned cuff and the thickness of each moving plate.

Use a single deterministic elapsed-time source. Evaluate the action with u = (elapsed modulo 12) / 12. Bind transforms, deformation, material phase and event timing to that value. Evaluate each pose directly or replay a precomputed periodic solution. Pausing or throttling the tab must not introduce integration drift. At the wrap, match both pose and velocity, including child transforms and shader normals. An endpoint reached at nonzero speed continues into the next frame without an extra hold.

## Three frames to design around

- 0 s — the bar starts forward in its raised home position, and ten pin necks are held above the empty deck.
- 6 s — the bar reaches the back of its low sweep with clearance to the rack and pit lip.
- 9 s — it rises to its return path, leaving the painted spots unobscured before going forward overhead.

## Camera, cinematic mode and controls

On the side orbit, let the viewer look into the pit below the raised pins. On the opposite side expose the paired sweep guides. Keep the centre of the orbit near the pin deck so the distal approach does not conceal the four different heights of the bar.

Start playback immediately in the saved fixed view. Hold the camera perfectly still until a deliberate camera input. **C / Cinematic** starts a slow 360° orbit around the entire miniature, taking exactly 24 seconds, or two 12-second action loops. Use a stable up vector and a camera phase independent of the wrapped action phase. Keep the complete moving envelope in frame. Start the orbit from the current view with smooth easing, and restore the exact saved composition when Cinematic is switched off.

A deliberate drag or scroll enters manual inspection. Orbit about the same subject and clamp zoom before the near plane cuts the foreground. Return to a steady view on release. **Space** pauses or resumes scene and cinematic time together. **R / Reset View** restores time zero, the opening lens, the saved pose and fixed-camera playback. Treat a wall that obscures the back view as a removable cutaway. Fade the obstructing panel while keeping its daylight occlusion stable. Retain the subject geometry, supporting props and their shadows through the fade.

Put small **CINEMATIC** and **RESET VIEW** controls in the lower right, with keyboard equivalents and a discreet “Click for sound” hint. Fade the controls after about ten seconds of inactivity and wake them on pointer movement or keyboard focus. Keep the title in the browser tab and the picture clear of captions. Let only actual buttons consume pointer events.

## Original sound

Use quiet muted-key music, rubber guide-wheel noise along each straight movement and a cushioned latch at the parked height. Shape a short room reflection like a long low hall. There is no rolling ball or falling pin in this maintenance cycle.

Generate the score, ambience and effects with Web Audio oscillators, filtered seeded noise and shaped gain envelopes. Start or resume the AudioContext on the first click or tap and join the current scene phase. Place local action cues at the part making the sound and use the rendered camera orientation for stereo position. Fit the complete musical phrase into the 12 s action loop using whole bars. Repeat that score twice during each cinematic circuit. Crossfade noise beds at their boundary. Pause or reset the audio transport with the scene, allow a short gain ramp to prevent clicks, and do not create a second set of voices after a reset. Log sound activation and timestamped action cues once per actual event, never once per animation frame.

## Rendered checks

From the fixed camera the reflection of the sweep should approach the painted spots before the real bar crosses them. All ten pins must remain physically supported, and the bar's route must have visible clearance beneath them throughout.

Pause with the bar midway over the spots. Trace its contact-free route to the pit from a side view. Check that the raised red neck bands do not clip the rack and that a dry board reflects a wider, weaker window edge than the adjacent oiled lane.

You must test the actual rendered HTML in **local headed Chromium**, using browser MCP or Playwright with a visible browser. Open the file directly from disk. Disable network access before reload and watch for page errors, missing resources, shader compile failures and WebGL errors. Wait for a painted frame. Inspect the composition at 1280 × 720 and at a portrait size such as 390 × 844. Verify the original shot stays still while the subject moves, all important shapes fit, and a foreground control never obscures the action after fading.

Inspect the three reference states above and watch a complete 12 s action cycle. Compare fixed-camera renders at 0 and 12 s under identical conditions, then inspect one frame on either side of the seam to catch a repeated frame, velocity jump or flickering surface. A paused test clock may expose exact times to the browser tools. Run **Cinematic** for its full 24 s circuit, inspect the back quarter and check that it passes the starting azimuth once. Exercise pause/resume, a manual inspection, Cinematic exit and Reset View. After the first click, check event logs against the visible actions and make sure a second click does not start a duplicate soundtrack. Correct visible failures and repeat the affected check. Claim only checks actually observed.

## Single-file HTML delivery

Draw everything in code, including reflections, environment, textures, markings, geometry, light and sound. You may use any rendering library or native browser graphics API, with the complete runtime, shaders, styles and dependencies embedded in the delivered HTML. Generate all visual and audio assets at runtime from code. Exclude CDNs, URL imports, network fetches, downloaded fonts and prebuilt images, HDRIs, models or recordings, including base64 copies. Keep procedurally generated detail repeatable with a fixed seed. Render at antialiased display resolution with a full-window canvas. Keep materials continuous on resize and exclude pixelation, dithering filters, watermarks and postprocessing that obscures the miniature.

Deliver only the complete, offline HTML source beginning with `<!doctype html>` and ending with `</html>`, with zero startup console errors.