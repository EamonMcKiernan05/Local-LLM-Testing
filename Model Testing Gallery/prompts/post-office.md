# Post Office

Create one complete, self-contained HTML file rendering **Post Office** as a photorealistic, real-time 3D miniature in daylight. Open on the fixed composition described below. Build the entire scene in code. Use the suggested dimensions as modelling targets and keep proportions, material scale and clearances consistent from every angle.

## Furnish the scene

Build a village post office that handles letters, parcels and collections. The red-labelled package sits between a public writing shelf, a timber sorting wall and a canvas mailbag stand visible beyond the grille. Keep a clean sightline from the pan to the open side of the scale.

Build all six groups below as part of the miniature. In the fixed opening shot, show the first five in overlapping foreground, middle-distance and background layers. Give each a recognisable silhouette. Use the last group to furnish the reverse side seen during the orbit. Place the dominant subject and the largest piece in each group before adding material effects. Have every group in place on the first fully rendered frame. Keep the named fittings, stock and loose objects physically present when seen from the side. If the build budget gets tight, simplify repeated meshes and instance stock while retaining the different silhouettes and occupied surfaces.

- **Public writing shelf.** Place a sloping oak writing surface, a chained pen on a brass plate, a rack of forms in three colours, a jar of envelope moisteners, and a stool with a worn foot rail. Tuck the stool beneath the shelf and leave one form half withdrawn from its slot. Place the writing station on the customer side of the queue rail.

- **Counter beside the scale.** Include a date stamp in its cradle, a pad with an ink-stained corner, a dispenser of parcel labels, a short measuring stick set into the counter, and a coil of cotton parcel string. Keep these at one end of the counter so the clerk's hands can lift the original parcel unobstructed. Carry the string's loose end to the wrapper edge.

- **Sorting wall.** Model a timber pigeonhole bank, bundles of sorted envelopes in two sizes, a narrow shelf for large flat packets, a rack of delivery-route cards, and a rolling date board. Divide the pigeonholes by real dividers, with some bundles standing proud. Show the depth of the empty route-card slot for the bundle waiting to go out.

- **Mailbag station.** Build a four-hook canvas bag stand, a low parcel cage on wheels, a sack-seal press fixed to a shelf, a box of paper tie labels, and a stout dolly for heavy parcels. Rest one bag open in the frame and let the others collapse against their hooks. Pack the cage only to half height so its mesh silhouette stays visible.

- **Street outside the door.** Show a recessed posting slot, a bicycle with a front delivery carrier, a shop awning next door, a short run of cobbles, and a timetable on a village noticeboard. Use muted colour on the awning so the red label remains the small bright accent. The bicycle and recessed threshold should cast real shadows into the doorway.

- **Back counter return.** Include a lockable stamp-stock cabinet, a shallow till drawer, a shelf of small mailing cartons, a coat hook with a delivery cap, and a high transom looking into the sorting room. Leave a partly folded mailing carton on the return shelf. Give the transom a solid reveal and enough depth to see a strip of shelving behind it.

**Evidence of use.** Add a waiting customer with a rolled parcel tube held upright behind the queue rail. Put a date stamp on the parcel label matching the stamp beside the counter. Leave the customer's silhouette against the pigeonholes and the clerk's hands against a quieter part of the weighing station. Ground any supporting figures or parked equipment at their actual contact points. Keep additional activity within the original closed loop.

## Fixed camera and composition

Make a small village post office with a timber counter, a grille window and a red parcel on a mechanical scale. Look across the queue rail toward a clerk checking the weight. Use one open side of the scale housing so its spring linkage and dial are visible together from the fixed view.

Use a 24° elevated long-lens view from the customer's side. Cant the scale slightly toward the lens so the same shot shows its face and open side. Frame the cutaway as one complete miniature. Give exposed floors and walls thickness. Keep the narrow surround outside the built scene. Compose for 16:9 and preserve the full shot when the window is resized.

Place the scale at a corner of the counter so both dial and cutaway side are visible. Set the queue rail low across the foreground and keep the clerk's hands above the red-labelled parcel. Behind the grille include sorted pigeonholes, a pad of blank forms and a roll of twine. Give the scale base space around its feet and keep the countertop horizontal.

Use a long-lens perspective with roughly 20–27° vertical field of view. Move the camera back until the entire miniature fits. Keep the specified downward viewing angle independent of the lens angle. Compose the full 16:9 picture first. On a narrow screen reserve the missing aspect space outside the populated 16:9 composition. Keep the same sightline, contact points and cut edges visible.

Fit the populated footprint close to the opening frame, roughly 82–90% of its limiting dimension at 16:9, with a narrow border outside the set. Hold the prescribed camera angle and the subject’s apparent size. Bring adjacent scenery inward, step down tall foreground props, or place the next bay through a real opening if all the stock initially forces a wider lens. Reserve clear space for the specified action, sightline and paths. Group the perimeter stock at multiple heights. Give storage racks side panels, intermediate shelves and occupied lower levels. Keep daylight strong enough to distinguish their contents. Use instanced meshes and varied profiles for repeated stock while preserving the six distinct groups.

## Geometry, supports and surroundings

Build the scale pan, its parallelogram support, pointer shaft and a slightly yellowed dial cover. Draw the graduations and a few legible major values in code. Wrap the parcel in brown paper with a correctly folded end, a crossed string and a small red postage label visible from the camera.

Link the pointer to the pan displacement with a calibrated angular range. Generate the tick marks at sufficient resolution to remain distinct around the needle.

Construct the pan on two parallel links with pinned ends so it remains level. Model a spring constrained by seats and a separate pointer spindle driven by the pan movement. The dial is an arc with generated ticks and a clear zero mark. Give the parcel folded paper corners and string that presses shallowly into the wrapper.

## Materials and surface detail

Make the red postage label matte, the brass trim softly worn and the spring steel smoother near its attachment eyes. Use the dial's off-white face as a neutral reference. Put smudges along the brass edge on the customer side and keep the dial centre clean for reading.

Create all printed markings on a local procedural surface, at enough resolution for the nearest allowed camera distance. Keep ink, paper grain and the surrounding material in separate channels. Use mipmaps or analytic filtering to preserve line weights at steep viewing angles. Offset raised edges and thickness physically so the sheet or printed face can cast a narrow contact shadow. Where an object sits over a marking, let actual visibility and shadow govern the result. Inspect the stationary ink while moving the camera to catch texture swimming or raster crawl. Give the printed content a border of its own paper colour in the texture atlas and generate mip levels to protect that border. Use separate edge geometry only where its thickness affects silhouette or shadow.

## Daylight and reflections

Use bright midday light through a glazed front door. Put its mullion shadow across the counter but leave the dial in even sky fill. Make the red label matte, the worn brass counter strip polished along its edge and the scale glass reflective only at oblique angles.

Place the bright front door far enough to the side that its reflection misses the indicator tip. Cast the grille's shadow on the rear work surface and a mullion shadow beside the scale. The daylight gap beneath the lifted parcel should be darker than the visible lit rim of the pan.

Work in linear light. Give the sun a finite angular size and use the stated openings, roof or outdoor sky to shape the daylight. Where direct sun is specified, let shadow edges sharpen near their caster and widen with distance. Use restrained contact darkening only at real joins. Match the generated outside world in reflections to the direction and colour of the actual daylight. Lock exposure and white balance for the full loop and orbit, then tone-map once for display.

## Motion, contacts and timing

Over 12 seconds the clerk lifts the parcel a centimetre, holds it, and sets it back. Move both hands with the side faces. Let pan deflection and needle angle respond to the supported weight, with gentle damped settling trimmed to reach the exact resting state before the loop closes.

Use a 12 s unload-and-reload cycle. Choose a short pan stroke, about 3 mm, and a roughly 10 mm parcel lift, enough to leave a real gap even after the empty pan springs up. Transfer load smoothly from the pan to the two hands. Drive the spring length and pointer from supported load with a small damped settle that fully resolves before the seam.

Use the fully supported and fully lifted states to calibrate the needle's two endpoints. Derive the visible length of the spring from pan displacement and reserve room inside its housing for the empty-pan rebound.

Define the parcel, contact plane and empty pan height before drawing any springs. Use one normal load variable that drops to zero as the hands take the parcel and grows again only when the parcel reaches the pan. Use that load for both spring deflection and the pointer target. Clamp visible reaction to the physical pan stops. Evaluate the damped response as a finite, repeatable curve, with enough quiet time before the loop boundary for the pointer to settle exactly on its starting tick.

Use a single deterministic elapsed-time source. Evaluate the action with u = (elapsed modulo 12) / 12. Bind transforms, deformation, material phase and event timing to that value. Evaluate each pose directly or replay a precomputed periodic solution. Pausing or throttling the tab must not introduce integration drift. At the wrap, match both pose and velocity, including child transforms and shader normals. An endpoint reached at nonzero speed continues into the next frame without an extra hold.

## Three frames to design around

- 0 s — the red-labelled parcel rests on the pan and the pointer indicates its starting mass.
- 6 s — the needle settles close to zero as the hands carry the parcel clear of the risen pan.
- 12 s — the parcel and its red label are back at the original level and the pointer has settled.

## Camera, cinematic mode and controls

Circle the counter to show the parallel links side-on and then the dial face-on. The fixed three-quarter angle should make both the major scale marks and the small space beneath the package visible without magnifying the gauge into a separate overlay.

Start playback immediately in the saved fixed view. Hold the camera perfectly still until a deliberate camera input. **C / Cinematic** starts a slow 360° orbit around the entire miniature, taking exactly 24 seconds, or two 12-second action loops. Use a stable up vector and a camera phase independent of the wrapped action phase. Keep the complete moving envelope in frame. Start the orbit from the current view with smooth easing, and restore the exact saved composition when Cinematic is switched off.

A deliberate drag or scroll enters manual inspection. Orbit about the same subject and clamp zoom before the near plane cuts the foreground. Return to a steady view on release. **Space** pauses or resumes scene and cinematic time together. **R / Reset View** restores time zero, the opening lens, the saved pose and fixed-camera playback. Treat a wall that obscures the back view as a removable cutaway. Fade the obstructing panel while keeping its daylight occlusion stable. Retain the subject geometry, supporting props and their shadows through the fade.

Put small **CINEMATIC** and **RESET VIEW** controls in the lower right, with keyboard equivalents and a discreet “Click for sound” hint. Fade the controls after about ten seconds of inactivity and wake them on pointer movement or keyboard focus. Keep the title in the browser tab and the picture clear of captions. Let only actual buttons consume pointer events.

## Original sound

Use an understated village-room motif, soft indoor air, paper creak as the fingers take the weight and a gentle contact when the parcel comes back onto the pan. Time one faint spring response to the needle's settle. Avoid a register bell or unrelated postal announcements.

Generate the score, ambience and effects with Web Audio oscillators, filtered seeded noise and shaped gain envelopes. Start or resume the AudioContext on the first click or tap and join the current scene phase. Place local action cues at the part making the sound and use the rendered camera orientation for stereo position. Fit the complete musical phrase into the 12 s action loop using whole bars. Repeat that score twice during each cinematic circuit. Crossfade noise beds at their boundary. Pause or reset the audio transport with the scene, allow a short gain ramp to prevent clicks, and do not create a second set of voices after a reset. Log sound activation and timestamped action cues once per actual event, never once per animation frame.

## Rendered checks

**Opening-frame check.** At thumbnail size read the scale, writing shelf and mailbag stand. At full size distinguish the route cards from the packets in the sorting wall. While the parcel is raised, the pan gap and near-zero pointer must still show against the furnished room.

Capture the fixed opening frame with the interface faded, before using zoom or Cinematic. At a 480 × 270 thumbnail, identify the subject and the two supporting shapes named in the check above. At 1280 × 720 verify that at least three specified objects from each of the first five groups can be picked out in that same shot. During the orbit, check all five items in each of the six groups, their contact with the set, and their clearance from the animated subject. If an area reads as bare flooring, a blank wall or a closed box when its furnishings should be visible, re-stage the pieces, open the shelving or improve the daylight, then render and inspect the fixed shot again.

The dial should read close to zero while the parcel is held and return to its original weight when the pan bears it. Keep a thin daylight gap under the lifted parcel. It should disappear precisely when the paper meets the pan.

At peak lift inspect the air gap under all four parcel corners and the needle near its printed zero. After reload compare the pointer with its initial tick and the compressed spring with the pan height. Follow both arms when the handover occurs to confirm they remain in contact with the paper.

You must test the actual rendered HTML in **local headed Chromium**, using browser MCP or Playwright with a visible browser. Open the file directly from disk. Disable network access before reload and watch for page errors, missing resources, shader compile failures and WebGL errors. Wait for a painted frame. Inspect the composition at 1280 × 720 and at a portrait size such as 390 × 844. Verify the original shot stays still while the subject moves, all important shapes fit, and a foreground control never obscures the action after fading.

Inspect the three reference states above and watch a complete 12 s action cycle. Compare fixed-camera renders at 0 and 12 s under identical conditions, then inspect one frame on either side of the seam to catch a repeated frame, velocity jump or flickering surface. A paused test clock may expose exact times to the browser tools. Run **Cinematic** for its full 24 s circuit, inspect the back quarter and check that it passes the starting azimuth once. Exercise pause/resume, a manual inspection, Cinematic exit and Reset View. After the first click, check event logs against the visible actions and make sure a second click does not start a duplicate soundtrack. Correct visible failures and repeat the affected check. Claim only checks actually observed.

## Single-file HTML delivery

Draw everything in code, including reflections, environment, textures, markings, geometry, light and sound. You may use any rendering library or native browser graphics API, with the complete runtime, shaders, styles and dependencies embedded in the delivered HTML. Generate all visual and audio assets at runtime from code. Exclude CDNs, URL imports, network fetches, downloaded fonts and prebuilt images, HDRIs, models or recordings, including base64 copies. Keep procedurally generated detail repeatable with a fixed seed. Render at antialiased display resolution with a full-window canvas. Keep materials continuous on resize and exclude pixelation, dithering filters, watermarks and postprocessing that obscures the miniature.

Deliver only the complete, offline HTML source beginning with `<!doctype html>` and ending with `</html>`, with zero startup console errors.
