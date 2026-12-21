# Signal Box

Create one complete, self-contained HTML file rendering **Signal Box** as a photorealistic, real-time 3D miniature in daylight. Open on the fixed composition described below. Build the entire scene in code. Use the suggested dimensions as modelling targets and keep proportions, material scale and clearances consistent from every angle.

## Furnish the scene

Build a working two-level signal box with a desk at the glazed lookout and a cramped mechanical floor underneath. The active lever is central, but a real siding, platelayer's hut and distant overbridge should lead the eye beyond the glass.

Build all six groups below as part of the miniature. In the fixed opening shot, show the first five in overlapping foreground, middle-distance and background layers. Give each a recognisable silhouette. Use the last group to furnish the reverse side seen during the orbit. Place the dominant subject and the largest piece in each group before adding material effects. Have every group in place on the first fully rendered frame. Keep the named fittings, stock and loose objects physically present when seen from the side. If the build budget gets tight, simplify repeated meshes and instance stock while retaining the different silhouettes and occupied surfaces.

- **Stair and entrance.** Place an external flight of timber steps, a boot scraper at the landing, a glazed door with a brass push plate, a peg rail holding a weather coat, and a shallow box of clean lamps. Put the box outside the operator's route, on a shelf over the top stair. Let the glazed landing borrow light from the track side.

- **Beside the lever frame.** Include a metal lever-number strip, a shelf of block instruments, a brass bell with a separate striker, a shallow tray for message slips, and a fixed shelf clock. Set the instruments slightly above the lever line and keep the bell still. Leave one dark opening between units behind the moving operator's hand.

- **Signaller's desk.** Model an open train register, an angled writing board, a shaded desk lamp with its bulb off, a pigeonhole for timetable sheets, and a mug on a timber coaster. Slide the register halfway under the writing board and put the mug at the calmer end by the window. Preserve the broad uninterrupted view across the tracks.

- **Mechanical floor.** Build a row of guide rollers for the rods, an oiler with a long spout in its holder, a bolted bell-crank support, a floor hatch parked against a cleat, and a rack of spare clevis ends. Space the guide rollers so the selected rod can be followed from crank to outside. Set the oil can and loose parts below the fixed section of floor.

- **Siding through the windows.** Show a timber buffer stop, a small platelayer's hut, a stack of replacement sleepers, a fixed signal post with ladder, and a low masonry overbridge beyond the turnout. Keep the rails free of trains. Show a path in the ballast leading to the hut and let one sightline run all the way through the overbridge arch.

- **Back of the building.** Include a cast stove with its door shut, a coal scuttle on a hearth plate, a bench with a folded cushion, a narrow washbasin with a dry enamel bowl, and a row of clipped conduit under the sill. Run the stove pipe to the roof and let the bench sit under the high part of the siding view. Reveal the building skin around the rear return.

**Evidence of use.** Lay the open register at the same desk position that catches the spring sun, and leave a short entry unfinished under a weighted pencil. Make the view from that stool line up with the buffer stop, hut and overbridge. Keep the siding quiet, with the one operator working the original lever. Ground any supporting figures or parked equipment at their actual contact points. Keep additional activity within the original closed loop.

## Fixed camera and composition

Build a railway signal box with a row of painted levers, a glazed lookout and an exposed strip of linkage beneath the floor. Look diagonally along the lever row toward a signal operator, leaving a view through the windows of the train-free siding, its trackside hut and the far overbridge. Use the cut front edge to reveal the rodding.

Use a 30° elevated orthographic shot. Give the cut floor a narrow exposed edge and keep the selected lever visible in the top and bottom halves of the mechanism. Frame the cutaway as one complete miniature. Give exposed floors and walls thickness. Keep the narrow surround outside the built scene. Compose for 16:9 and preserve the full shot when the window is resized.

Place the row of levers parallel to the windows and use the cut floor to reveal the selected lever's full route to the rodding. Keep the siding rails clear of rolling stock and furnish both edges of the track beyond the glass. Add timber floorboards, a wall-mounted line diagram and a shallow locker away from the operator. Let the moving rod pass through a fixed roller guide before it leaves the cut edge.

Keep parallel edges parallel. Fit the orthographic vertical span from the projected bounds of the complete slice at the specified elevation. Save the resulting span, target and camera quaternion as the reset pose. Compose the full 16:9 picture first. On a narrow screen reserve the missing aspect space outside the populated 16:9 composition. Keep the same sightline, contact points and cut edges visible.

Fit the populated footprint close to the opening frame, roughly 82–90% of its limiting dimension at 16:9, with a narrow border outside the set. Hold the prescribed camera angle and the subject’s apparent size. Bring adjacent scenery inward, step down tall foreground props, or place the next bay through a real opening if all the stock initially forces a wider lens. Reserve clear space for the specified action, sightline and paths. Group the perimeter stock at multiple heights. Give storage racks side panels, intermediate shelves and occupied lower levels. Keep daylight strong enough to distinguish their contents. Use instanced meshes and varied profiles for repeated stock while preserving the six distinct groups.

## Geometry, supports and surroundings

Give each lever a curved steel handle, latch grip, curved slot and bolted quadrant plate. Link one lever below the floor to a bell crank and a visible run of rods in adjustable guides. Lay a modest track diagram behind the operator and generate its lines and labels in code.

Use the same pin coordinates for the floor crank and the pushrod. Keep lever colour on the paint layer while edge wear exposes a separate steel response.

Construct the selected lever as a rigid arm rotating about a floor-frame pivot. Couple its heel to a crank through a pinned link and connect the other crank arm to a guided pushrod. Give the latch its own short travel and visible front and rear detents. Position the operator's elbow so the hand can follow the grip clear of adjacent handles.

## Materials and surface detail

Use local enamel wear on the sides of the lever where it passes the quadrant. Polish the grip and top of the latch and give the fixed cast frame a rougher black finish. Render the small route diagram directly in code with line weight that survives the normal shot.

Render paint as a dielectric layer over a substrate. In a chipped region, expose the substrate and change its roughness and reflection together. Give broad painted faces enough subtle curvature to bend the main opening's highlight. Add rolled or chamfered edges where the object is made from sheet or cast metal, choosing the radius from the section thickness. At the default zoom, keep the whole form, the working joint and variations in its finish legible at their respective scales. Fade finer damage before it resolves into scattered black or white pixels. As starting material targets, put intact enamel near perceptual roughness 0.25–0.45 and dusty exposed surfaces nearer 0.65. Keep intact opaque paint nonmetallic even when the support beneath is steel.

## Daylight and reflections

Use clear spring morning sunlight through the lookout. Window frames should throw long, separate shadows onto the floor between the quadrants. Give the frequently gripped handles a polished gradient and leave the cast support frames dull enough to preserve their shape.

Use a spring-morning window to throw one diagonal bar of sunlight across the active lever. Its shadow should move over a neighbouring stationary quadrant during travel. Under the floor keep the rod readable by pale side fill through the cut wall.

Work in linear light. Give the sun a finite angular size and use the stated openings, roof or outdoor sky to shape the daylight. Where direct sun is specified, let shadow edges sharpen near their caster and widen with distance. Use restrained contact darkening only at real joins. Match the generated outside world in reflections to the direction and colour of the actual daylight. Lock exposure and white balance for the full loop and orbit, then tone-map once for display.

## Motion, contacts and timing

During a 12-second maintenance cycle, the operator releases one latch, draws the lever to its rear detent, pauses and resets it. Derive rod travel from the crank, keep the guides fixed and solve the wrist to follow the curved grip. The siding stays empty.

Time one release, throw, rear seating and return to the original detent over 12 s. Lift the latch far enough to clear its notch before wheel or rod motion begins. Set the rod position by the crank geometry with its axis constrained in the fixed guides. Choose link lengths that keep all eyes joined on the full stroke.

Use a break in the floorboard only where the selected heel passes through. Sweep the rigid heel around its pivot to size the opening and leave the surrounding boards intact to support the frame.

Build a little working skeleton before dressing the joints. Give every pin a centre, an axis and a parent transform in model units. Evaluate the driving coordinate first, then the dependent links, then hands, sleeves and flexible covers. Use one consistent solution branch at a reversal. Compare fixed lengths at both limits and at two intermediate angles. A link can be the right length in the end poses and still cut through its frame halfway. Size the collision envelope to include the head of a pin, a turned cuff and the thickness of each moving plate.

Use a single deterministic elapsed-time source. Evaluate the action with u = (elapsed modulo 12) / 12. Bind transforms, deformation, material phase and event timing to that value. Evaluate each pose directly or replay a precomputed periodic solution. Pausing or throttling the tab must not introduce integration drift. At the wrap, match both pose and velocity, including child transforms and shader normals. An endpoint reached at nonzero speed continues into the next frame without an extra hold.

## Three frames to design around

- 0 s — the handle is in its front detent and the selected rod is at its first guide position.
- 6 s — when the rear detent seats after the full throw, mark the rod displacement against a guide.
- 12 s — the original detent and starting guide marks line up again.

## Camera, cinematic mode and controls

As the orbit reaches the opposite bank of windows expose the space between the operator and the floor frame. Then show the rod train from the cut edge. Use the fixed view to show the same coloured handle above the boards and its crank below them.

Start playback immediately in the saved fixed view. Hold the camera perfectly still until a deliberate camera input. **C / Cinematic** starts a slow 360° orbit around the entire miniature, taking exactly 24 seconds, or two 12-second action loops. Use a stable up vector and a camera phase independent of the wrapped action phase. Keep the complete moving envelope in frame. Start the orbit from the current view with smooth easing, and restore the exact saved composition when Cinematic is switched off.

A deliberate drag or scroll enters manual inspection. Orbit about the same subject and clamp zoom before the near plane cuts the foreground. Return to a steady view on release. **Space** pauses or resumes scene and cinematic time together. **R / Reset View** restores time zero, the opening lens, the saved pose and fixed-camera playback. Treat a wall that obscures the back view as a removable cutaway. Fade the obstructing panel while keeping its daylight occlusion stable. Retain the subject geometry, supporting props and their shadows through the fade.

Put small **CINEMATIC** and **RESET VIEW** controls in the lower right, with keyboard equivalents and a discreet “Click for sound” hint. Fade the controls after about ten seconds of inactivity and wake them on pointer movement or keyboard focus. Keep the title in the browser tab and the picture clear of captions. Let only actual buttons consume pointer events.

## Original sound

Give the scene a restrained original tune, soft room ambience, one crisp release click and a heavier latch seat at the returning detent. A quieter rod slide belongs underneath the floor during travel. Keep the empty siding free of train or signalling sounds.

Generate the score, ambience and effects with Web Audio oscillators, filtered seeded noise and shaped gain envelopes. Start or resume the AudioContext on the first click or tap and join the current scene phase. Place local action cues at the part making the sound and use the rendered camera orientation for stereo position. Fit the complete musical phrase into the 12 s action loop using whole bars. Repeat that score twice during each cinematic circuit. Crossfade noise beds at their boundary. Pause or reset the audio transport with the scene, allow a short gain ramp to prevent clicks, and do not create a second set of voices after a reset. Log sound activation and timestamped action cues once per actual event, never once per animation frame.

## Rendered checks

**Opening-frame check.** At thumbnail size recognise the lever row, glazed desk and buffer stop. At full size see the difference between the fixed block instruments and moving floor rod. The empty rails should lead past the hut toward the overbridge throughout the cycle.

Capture the fixed opening frame with the interface faded, before using zoom or Cinematic. At a 480 × 270 thumbnail, identify the subject and the two supporting shapes named in the check above. At 1280 × 720 verify that at least three specified objects from each of the first five groups can be picked out in that same shot. During the orbit, check all five items in each of the six groups, their contact with the set, and their clearance from the animated subject. If an area reads as bare flooring, a blank wall or a closed box when its furnishings should be visible, re-stage the pieces, open the shelving or improve the daylight, then render and inspect the fixed shot again.

The chosen lever should make its role clear from hand to floor linkage to moving rod. Neighbouring handles and rods stay still. As the lever clears a stripe of sunlight, its moving shadow should briefly cross the next quadrant.

Pause during release and verify the latch clears before the lever moves. At the rear detent trace from grip to crank to sliding rod and compare neighbouring rods against their fixed guides. Return to the sunny starting position and check the shadow and rod ends have the original alignment.

You must test the actual rendered HTML in **local headed Chromium**, using browser MCP or Playwright with a visible browser. Open the file directly from disk. Disable network access before reload and watch for page errors, missing resources, shader compile failures and WebGL errors. Wait for a painted frame. Inspect the composition at 1280 × 720 and at a portrait size such as 390 × 844. Verify the original shot stays still while the subject moves, all important shapes fit, and a foreground control never obscures the action after fading.

Inspect the three reference states above and watch a complete 12 s action cycle. Compare fixed-camera renders at 0 and 12 s under identical conditions, then inspect one frame on either side of the seam to catch a repeated frame, velocity jump or flickering surface. A paused test clock may expose exact times to the browser tools. Run **Cinematic** for its full 24 s circuit, inspect the back quarter and check that it passes the starting azimuth once. Exercise pause/resume, a manual inspection, Cinematic exit and Reset View. After the first click, check event logs against the visible actions and make sure a second click does not start a duplicate soundtrack. Correct visible failures and repeat the affected check. Claim only checks actually observed.

## Single-file HTML delivery

Draw everything in code, including reflections, environment, textures, markings, geometry, light and sound. You may use any rendering library or native browser graphics API, with the complete runtime, shaders, styles and dependencies embedded in the delivered HTML. Generate all visual and audio assets at runtime from code. Exclude CDNs, URL imports, network fetches, downloaded fonts and prebuilt images, HDRIs, models or recordings, including base64 copies. Keep procedurally generated detail repeatable with a fixed seed. Render at antialiased display resolution with a full-window canvas. Keep materials continuous on resize and exclude pixelation, dithering filters, watermarks and postprocessing that obscures the miniature.

Deliver only the complete, offline HTML source beginning with `<!doctype html>` and ending with `</html>`, with zero startup console errors.