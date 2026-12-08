# Car Wash

Create one complete, self-contained HTML file rendering **Car Wash** as a photorealistic, real-time 3D miniature in daylight. Open on the fixed composition described below. Build the entire scene in code. Use the suggested dimensions as modelling targets and keep proportions, material scale and clearances consistent from every angle.

## Furnish the scene

Frame the coral hatchback between the travelling dryer and a lit attendant's booth. Give the bay a service wall, a stocked valeting bench and a short stretch of bright forecourt beyond the exit. The wet lane is the only open path through this equipment.

Build all six groups below as part of the miniature. In the fixed opening shot, show the first five in overlapping foreground, middle-distance and background layers. Give each a recognisable silhouette. Use the last group to furnish the reverse side seen during the orbit. Place the dominant subject and the largest piece in each group before adding material effects. Have every group in place on the first fully rendered frame. Keep the named fittings, stock and loose objects physically present when seen from the side. If the build budget gets tight, simplify repeated meshes and instance stock while retaining the different silhouettes and occupied surfaces.

- **Entry island.** Place a ticket pedestal with a sloped face, a kerb with rubber corner guards, a short stack of guide cones, a perforated boot scraper, and a freestanding programme board. Group the items on a raised island at the entrance, clear of the wheel guides. Angle the face of the pedestal into sunlight so it reads above the dark wet lane.

- **Dryer service wall.** Include a row of rigid air ducts, a bolted access grille, a labelled isolation box, a manometer panel, and a bank of hose clips. Carry the duct up to the fixed feed and give the overhead carriage its own flexible carrier. Leave an obvious space between these fixed services and the moving arch.

- **Valeting bench.** Model a rack of microfibre cloths sorted by colour, a caddy of capped spray bottles, a bucket wringer with a lever, a foam-pad rack, and a wall hook with a short detailing brush. Keep supplies on the dry side of the kerb. Put a single folded cloth on the bench and reveal the remaining layers in the rack below.

- **Attendant's booth.** Build a cash drawer, a till with a receipt roll, a shelf of numbered tags, a stool with a foot ring, and a sliding service window with two tracks. Build the glass booth deep enough to contain the seated or leaning operator. Leave the till visible through the open service slit under the window reflection.

- **Exit forecourt.** Show a covered vacuum station, a looped vacuum hose on a post, a waste separator bin, a low planted kerb, and a fence with a service gate. Show a shallow piece of forecourt behind the hatchback. Keep the vacuum hose on its hook and shape the boundary of the wet zone inside the original connected floor surface.

- **Rear of the plant bay.** Include a vented equipment cupboard, three closed supply drums on a bunded tray, a cable ladder on brackets, a hanging pair of rubber gauntlets, and a maintenance chart in a clear sleeve. Show the drums upright with caps and handles, and lead the cable ladder to the overhead fixed connection. The reverse orbit should reveal access to the cupboard.

**Evidence of use.** Match a small numbered hangtag clipped to the parked car's interior mirror to the next tag on the booth rail. Fold one of the valeting cloths differently and lay it next to an empty slot in the caddy. Use the low entrance island and the booth as endpoints of a visibly usable customer route. Ground any supporting figures or parked equipment at their actual contact points. Keep additional activity within the original closed loop.

## Fixed camera and composition

Stage a single wash bay during its drying pass. Look along the lane from the entrance corner so a coral hatchback sits beneath a travelling blower arch and a glass booth frames the far end. Keep the near side open from floor to roof rail and let a coiled hose and grated drain explain how the bay is used.

Use a 30° elevated orthographic view along the bay diagonal. Keep the near roof truss out of the line between the lens, the arch and the car roof. Frame the cutaway as one complete miniature. Give exposed floors and walls thickness. Keep the narrow surround outside the built scene. Compose for 16:9 and preserve the full shot when the window is resized.

Lay out a single 7 m wash lane with the parked hatchback centred between short guide rails. Put the drain along the low side and the hose coil in a recess away from the car. Include a glass control booth at the far corner with a shallow step and sill. Keep the roof rails and return end of the cable carrier visible from the entrance.

Keep parallel edges parallel. Fit the orthographic vertical span from the projected bounds of the complete slice at the specified elevation. Save the resulting span, target and camera quaternion as the reset pose. Compose the full 16:9 picture first. On a narrow screen reserve the missing aspect space outside the populated 16:9 composition. Keep the same sightline, contact points and cut edges visible.

Fit the populated footprint close to the opening frame, roughly 82–90% of its limiting dimension at 16:9, with a narrow border outside the set. Hold the prescribed camera angle and the subject’s apparent size. Bring adjacent scenery inward, step down tall foreground props, or place the next bay through a real opening if all the stock initially forces a wider lens. Reserve clear space for the specified action, sightline and paths. Group the perimeter stock at multiple heights. Give storage racks side panels, intermediate shelves and occupied lower levels. Keep daylight strong enough to distinguish their contents. Use instanced meshes and varied profiles for repeated stock while preserving the six distinct groups.

## Geometry, supports and surroundings

Model a car with wheel wells, tyre sidewalls, dark window seals and a continuous clear coat. Give the blower arch two roller carriages on overhead tracks, downward slot nozzles and an articulated cable carrier. Build the booth windows as thin panes with distinct frames and an operator leaning over a till.

Build the carriage, arch and ducts as one moving hierarchy. Drive the damp-floor reflection from the current arch transform so it cannot lag a frame behind. Keep all visible liquid in one fixed, connected mesh or volume. Put surface effects on that object and keep its boundary sealed against the enclosing geometry, with zero visible gaps at the edges or across the water itself.

Give each blower leg a return duct and a roller carriage with a real axle. Lay out an overhead U-shaped cable carrier with fixed and travelling ends. Shape the hatchback roof crown, aerial and mirrors separately from the body. Place the darkest wet stripe in the shallow lane channel that actually drains toward the grate.

## Materials and surface detail

Treat the coral body as pigmented paint beneath a smooth clear coat. Show a few wide droplets as normal and roughness variations on the existing body skin. Give the grated drain slots actual depth and take the floor-water boundary under its frame. Leave the tyre tread, car paint and wet concrete visibly distinct.

Build reflections from the generated surroundings so the opening, dark furniture and neighbouring forms remain recognisable in a shiny surface. Let the broader material roughness determine the width of the reflected shape. A polished curved face should carry a distorted version of its surroundings with the distortion changing continuously around the silhouette. A rough neighbour should carry a broader, dimmer version of the same light. Never attach an illustrated white highlight to the base colour. Check that chips, scratches and grain stay registered while the reflected room changes under the orbit. Try a narrow perceptual roughness of 0.12–0.25 for a polished region and a substantially broader lobe on a worn neighbour. Judge both using the same reflected opening and fixed exposure.

## Water and its boundaries

Model the visible standing water in the lane as one fixed film covering the wet channel. Seal its boundary beneath the drain lip and slab edges. Vary thinness, roughness and coverage in that object's material. Give the drain openings a recessed dark interior and end the visible film at the inside edge of the metal, with no dry outline around the frame. Keep body droplets as surface shading on the car. They do not require separate liquid meshes.

## Daylight and reflections

Use bright noon light entering from the open exit. Cast a hard-edged doorway shape across the darker bay, then reflect a broken strip of that opening in the wet floor. Keep tyre rubber rough, fresh paint glossy and the concrete's damp margins less reflective than its wet centre.

Place the end opening across the car roof as a wide soft reflection and the wet lane as a longer broken one. The blower mast should split the doorway shadow on the floor. Let booth glass transmit the dark interior while catching a narrow edge of sky.

Work in linear light. Give the sun a finite angular size and use the stated openings, roof or outdoor sky to shape the daylight. Where direct sun is specified, let shadow edges sharpen near their caster and widen with distance. Use restrained contact darkening only at real joins. Match the generated outside world in reflections to the direction and colour of the actual daylight. Lock exposure and white balance for the full loop and orbit, then tone-map once for display.

## Motion, contacts and timing

Keep the car parked. Move the blower from bonnet to hatch and back on a smooth 14-second rail loop. Drive subtle dry streaks over existing droplets from the blower's footprint using a periodic material mask. Make all visible standing water one fixed, connected floor surface tucked under the drain surround and slab edges.

Use a 14 s out-and-back translation along one axis. Set nozzle clearance using the tallest part of the car, including its aerial. Sample distance from the moving arch projected onto body coordinates to thin the droplets. Recover the original distribution during the quiet part of the pass with a periodic mask consistent across the loop.

Choose wet-film normals and roughness in floor coordinates. Compute the blower footprint in car coordinates from the current arch transform, then phase the mask recovery so the reversal never wipes drops outside the nozzle path.

Define the guide as a line in the stationary frame, with a physical upper and lower limit. Derive the moving assembly from one scalar coordinate along that line. Evaluate the grip, fittings, cable ends and cast shadows after applying that transform. Compute maximum travel using the nearest actual moving surface, then check the full swept volume against its surroundings. Use continuous position and speed through approach and departure and leave a few legible frames at a specified dwell. Inspect the back of the mechanism, where a bracket offset can reveal hidden drift.

Use a single deterministic elapsed-time source. Evaluate the action with u = (elapsed modulo 14) / 14. Bind transforms, deformation, material phase and event timing to that value. Evaluate each pose directly or replay a precomputed periodic solution. Pausing or throttling the tab must not introduce integration drift. At the wrap, match both pose and velocity, including child transforms and shader normals. An endpoint reached at nonzero speed continues into the next frame without an extra hold.

## Three frames to design around

- 0 s — the parked car is below the near end of the rail and a wet reflection reaches the floor grate.
- 7 s — the arch reaches the far end of its pass, clearing the aerial and bodywork before reversal.
- 14 s — the arch returns, with the cable bend and visible droplet pattern back in their original states.

## Camera, cinematic mode and controls

In the side orbit expose both overhead rollers and the bow return of the cable carrier. Keep a view of the arch foot and its wet-floor counterpart in the first shot. The operator stays behind the glazing and the car wheels remain aligned with the guide rails.

Start playback immediately in the saved fixed view. Hold the camera perfectly still until a deliberate camera input. **C / Cinematic** starts a slow 360° orbit around the entire miniature, taking exactly 28 seconds, or two 14-second action loops. Use a stable up vector and a camera phase independent of the wrapped action phase. Keep the complete moving envelope in frame. Start the orbit from the current view with smooth easing, and restore the exact saved composition when Cinematic is switched off.

A deliberate drag or scroll enters manual inspection. Orbit about the same subject and clamp zoom before the near plane cuts the foreground. Return to a steady view on release. **Space** pauses or resumes scene and cinematic time together. **R / Reset View** restores time zero, the opening lens, the saved pose and fixed-camera playback. Treat a wall that obscures the back view as a removable cutaway. Fade the obstructing panel while keeping its daylight occlusion stable. Retain the subject geometry, supporting props and their shadows through the fade.

Put small **CINEMATIC** and **RESET VIEW** controls in the lower right, with keyboard equivalents and a discreet “Click for sound” hint. Fade the controls after about ten seconds of inactivity and wake them on pointer movement or keyboard focus. Keep the title in the browser tab and the picture clear of captions. Let only actual buttons consume pointer events.

## Original sound

Write a sparse electronic pulse and use a band-limited air rush that pans with the arch. Layer in quiet carriage rollers and a subdued booth hum. Leave brushes and spray jets silent during drying. Avoid a pronounced reversing impact on the smoothly eased rail movement.

Generate the score, ambience and effects with Web Audio oscillators, filtered seeded noise and shaped gain envelopes. Start or resume the AudioContext on the first click or tap and join the current scene phase. Place local action cues at the part making the sound and use the rendered camera orientation for stereo position. Fit the complete musical phrase into the 14 s action loop using whole bars. Repeat that score twice during each cinematic circuit. Crossfade noise beds at their boundary. Pause or reset the audio transport with the scene, allow a short gain ramp to prevent clicks, and do not create a second set of voices after a reset. Log sound activation and timestamped action cues once per actual event, never once per animation frame.

## Rendered checks

**Opening-frame check.** From the entrance recognise the ticket island, coral car and vacuum station at once. At the far end of the dryer pass, look through the arch to the booth till. The damp-floor reflection should contain the same arch and exit shapes that stand above it.

Capture the fixed opening frame with the interface faded, before using zoom or Cinematic. At a 480 × 270 thumbnail, identify the subject and the two supporting shapes named in the check above. At 1280 × 720 verify that at least three specified objects from each of the first five groups can be picked out in that same shot. During the orbit, check all five items in each of the six groups, their contact with the set, and their clearance from the animated subject. If an area reads as bare flooring, a blank wall or a closed box when its furnishings should be visible, re-stage the pieces, open the shelving or improve the daylight, then render and inspect the fixed shot again.

The arch must clear the roof aerial and wing mirrors at both extremes. The moving arch should interrupt the long highlight on the car, and its reflection in the wet lane should travel in the same direction as the real arch.

Pause at the roof aerial and inspect the minimum gap from the side and from above. Compare the arch foot with its wet-floor reflection at the two travel extremes. At reset the body droplets must match their starting map and the channel should show no line of uncovered floor along the drain.

You must test the actual rendered HTML in **local headed Chromium**, using browser MCP or Playwright with a visible browser. Open the file directly from disk. Disable network access before reload and watch for page errors, missing resources, shader compile failures and WebGL errors. Wait for a painted frame. Inspect the composition at 1280 × 720 and at a portrait size such as 390 × 844. Verify the original shot stays still while the subject moves, all important shapes fit, and a foreground control never obscures the action after fading.

Inspect the three reference states above and watch a complete 14 s action cycle. Compare fixed-camera renders at 0 and 14 s under identical conditions, then inspect one frame on either side of the seam to catch a repeated frame, velocity jump or flickering surface. A paused test clock may expose exact times to the browser tools. Run **Cinematic** for its full 28 s circuit, inspect the back quarter and check that it passes the starting azimuth once. Exercise pause/resume, a manual inspection, Cinematic exit and Reset View. After the first click, check event logs against the visible actions and make sure a second click does not start a duplicate soundtrack. Correct visible failures and repeat the affected check. Claim only checks actually observed.

## Single-file HTML delivery

Draw everything in code, including reflections, environment, textures, markings, geometry, light and sound. You may use any rendering library or native browser graphics API, with the complete runtime, shaders, styles and dependencies embedded in the delivered HTML. Generate all visual and audio assets at runtime from code. Exclude CDNs, URL imports, network fetches, downloaded fonts and prebuilt images, HDRIs, models or recordings, including base64 copies. Keep procedurally generated detail repeatable with a fixed seed. Render at antialiased display resolution with a full-window canvas. Keep materials continuous on resize and exclude pixelation, dithering filters, watermarks and postprocessing that obscures the miniature.

Deliver only the complete, offline HTML source beginning with `<!doctype html>` and ending with `</html>`, with zero startup console errors.
