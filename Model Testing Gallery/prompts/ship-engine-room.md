# Ship Engine Room

Create one complete, self-contained HTML file rendering **Ship Engine Room** as a photorealistic, real-time 3D miniature in daylight. Open on the fixed composition described below. Build the entire scene in code. Use the suggested dimensions as modelling targets and keep proportions, material scale and clearances consistent from every angle.

DO NOT TOUCH OR LOOK AT ANY FILES OUTSIDE THIS WORKSPACE OR IN ANY OTHER DSH WORKSPACES. DO NOT READ OR COPY CODE FROM ANY OTHER WORKSPACES. 

## Furnish the scene

Stage a tug's machinery space as an enclosure built around the green diesel. A gauge panel, workbench and visible upper hatch create three other places to look. Fixed service runs should turn corners, pass through actual bulkheads and arrive at the pieces they serve.

Build all six groups below as part of the miniature. In the fixed opening shot, show the first five in overlapping foreground, middle-distance and background layers. Give each a recognisable silhouette. Use the last group to furnish the reverse side seen during the orbit. Place the dominant subject and the largest piece in each group before adding material effects. Have every group in place on the first fully rendered frame. Keep the named fittings, stock and loose objects physically present when seen from the side. If the build budget gets tight, simplify repeated meshes and instance stock while retaining the different silhouettes and occupied surfaces.

- **Near walkway.** Place a bolted grating panel with lifting slots, a shallow coaming around the inspection access, a rail-mounted inspection lantern, a small bag of clean wiping cloths, and a fixed step down to the lower platform. Fix the lantern in its bracket. Leave the rail clear of the first visible crank throw and put the cloth bag on a stationary cleat.

- **Barring station.** Include a fixed control pedestal with a handwheel, a small speed scale, a parked turning bar in a retaining clip, a counter with mechanical number drums, and a maintenance log in a waterproof sleeve. Locate the engineer at the control position. Keep the loose bar secured and the pedestal mechanically distinct from the moving crank.

- **Auxiliary pump bay.** Model a bronze pump casing between two flanges, a strainer body with a bolted cap, a pair of fixed hand valves, an expansion elbow in the pipe, and a low steel drip tray. Follow the pipe up the bulkhead before crossing under the grating. Offset the bronze pump from the green engine so each has a visible outline.

- **Maintenance workbench.** Build a heavy vice on a short bench, a socket rail holding deep sockets, a tray of cover gaskets, a caged spare pressure gauge, and the removed inspection cover on a padded stand. Lean the cover face-out on a real support, with its bolt pattern matching the open casing. Keep the ironwork low beside the moving rod sightline.

- **Upper hatch and quay.** Show a steep companion ladder, a raised hatch curb, a folded canvas hatch cover, a section of quay bollard and rope outside, and a shed window visible across the quay. Build the quay strip at the proper height beyond the hatch. The ladder's two rails and rungs should catch daylight all the way down into the vessel.

- **Bulkhead on the orbit.** Include a gauge panel with several different dials, a line of bundled signal pipes, a vent trunk with a louvred return, a closed spares locker, and a framed engine diagram on clips. Attach dial capillaries to real clips and run the trunk into the deckhead. Let the orbit reveal support brackets on the hidden side of the pump bay.

**Evidence of use.** Put a blank space in the gasket tray with the same outline as the removed inspection cover. Use a spot of bright green paint on the selected pump flange and a corresponding mark on the diagram. Keep the engineer at the original control pedestal and maintain the view into the mechanism. Ground any supporting figures or parked equipment at their actual contact points. Keep additional activity within the original closed loop.

## Fixed camera and composition

Open a slice through the engine room of a small harbour tug moored for maintenance. From slightly above its grated walkway, frame a green marine diesel with one open inspection cover, a barred turning wheel and an engineer standing at the barring gear. Show a strip of bright quayside through the upper hatch.

Use a 28° elevated orthographic view aligned obliquely to the crankshaft. Keep the first crank throw clear of the handrail in projection. Frame the cutaway as one complete miniature. Give exposed floors and walls thickness. Keep the narrow surround outside the built scene. Compose for 16:9 and preserve the full shot when the window is resized.

Open a compact section through the tug's deck and bulkhead with the bright quay visible only at the upper hatch. Place the engine on two longitudinal bearers, the walkway along its service side and a separate turning-gear pedestal at the engineer's hands. Keep the removed inspection cover secured out of the mechanism and give the opening a proper bolted rim.

Keep parallel edges parallel. Fit the orthographic vertical span from the projected bounds of the complete slice at the specified elevation. Save the resulting span, target and camera quaternion as the reset pose. Compose the full 16:9 picture first. On a narrow screen reserve the missing aspect space outside the populated 16:9 composition. Keep the same sightline, contact points and cut edges visible.

Fit the populated footprint close to the opening frame, roughly 82–90% of its limiting dimension at 16:9, with a narrow border outside the set. Hold the prescribed camera angle and the subject’s apparent size. Bring adjacent scenery inward, step down tall foreground props, or place the next bay through a real opening if all the stock initially forces a wider lens. Reserve clear space for the specified action, sightline and paths. Group the perimeter stock at multiple heights. Give storage racks side panels, intermediate shelves and occupied lower levels. Keep daylight strong enough to distinguish their contents. Use instanced meshes and varied profiles for repeated stock while preserving the six distinct groups.

## Geometry, supports and surroundings

Build a common crankshaft with offset throws, paired bearings, connecting rods and pistons visible through the cut casing. Route fixed cooling pipes around the engine and include a raised sump rim, deck frames and a scale gauge. Group fasteners by flange and keep heavily handled fittings distinct from rough painted castings.

Set each connecting rod between its crank pin and the piston on the cylinder axis. Build its big-end cap and small-end pin around those same points.

Build at least two different phased crank throws on one common axis. Place one transparent sightline through the cut casing to reveal the moving rod, pin and cross-section of its bore. Keep the small-end pin constrained to the cylinder axis. Carry the cooling pipes on saddles bolted to the fixed casting and keep the walkway grating above its supports.

## Materials and surface detail

Chip the marine-green paint along service edges and reveal bare machined rings around the cover studs. Keep a thin oil film on moving webs as a material layer. Use thicker, duller finish on rough cast ribs. Give the raised sump rim underside thickness so it can cast a narrow shadow.

Treat the green enamel as a coating over rough cast iron. At a chipped cover edge replace paint with a rougher, darker exposed substrate, while machined crank webs catch a tighter, oil-coated highlight. Keep oil as a thin layer locked to each rotating face. Fit the interrupted hatch and railing into the reflected environment, so they can appear on a web even if the actual hatch is just outside the current frame. Read the exposure from the shaded conrod and lit flange together. Try a narrow perceptual roughness of 0.12–0.25 for a polished region and a substantially broader lobe on a worn neighbour. Judge both using the same reflected opening and fixed exposure.

## Daylight and reflections

Use midday light admitted through the open engine hatch. Let the grating throw small rectangles across the casing, and give the crank webs a soft oil sheen beneath the shadow line. Put warm reflected light from the painted bulkhead on the walkway edges.

The midday hatch should produce a real grid of shadows on one part of the crankcase and a broad reflected streak on a passing web. Give the bulkhead a modest warm bounce and make the fixed walkway readable even beneath its handrail.

Work in linear light. Give the sun a finite angular size and use the stated openings, roof or outdoor sky to shape the daylight. Where direct sun is specified, let shadow edges sharpen near their caster and widen with distance. Use restrained contact darkening only at real joins. Match the generated outside world in reflections to the direction and colour of the actual daylight. Lock exposure and white balance for the full loop and orbit, then tone-map once for display.

## Motion, contacts and timing

With the engine stopped, show a slow turning-gear inspection. Complete a single crank revolution in 12 seconds, solving each slider-crank linkage from a constant rod length. Keep the fixed casing and pipework still and the engineer's hands on the separate control pedestal.

For crank radius r, rod length L and rotation θ, use axial position r·cos(θ) + sqrt(L² − r²·sin²(θ)) for a centred slider. Subtract the chosen datum to place it in the bore. Use L greater than r, assign each throw its own phase and take 12 s per revolution. The slow inspection motion comes from the turning gear.

Check that the numeric distance between the crank pin and piston pin equals the rod's modelled length at the two dead centres and the two quarter turns. Inspect the actual rod-cap outline against the casing as well as the pin centres.

Build a little working skeleton before dressing the joints. Give every pin a centre, an axis and a parent transform in model units. Evaluate the driving coordinate first, then the dependent links, then hands, sleeves and flexible covers. Use one consistent solution branch at a reversal. Compare fixed lengths at both limits and at two intermediate angles. A link can be the right length in the end poses and still cut through its frame halfway. Size the collision envelope to include the head of a pin, a turned cuff and the thickness of each moving plate.

Use a single deterministic elapsed-time source. Evaluate the action with u = (elapsed modulo 12) / 12. Bind transforms, deformation, material phase and event timing to that value. Evaluate each pose directly or replay a precomputed periodic solution. Pausing or throttling the tab must not introduce integration drift. At the wrap, match both pose and velocity, including child transforms and shader normals. An endpoint reached at nonzero speed continues into the next frame without an extra hold.

## Three frames to design around

- 0 s — begin with the marked piston at top dead centre and the turning wheel moving steadily.
- 3 s — one quarter turn exposes the obliquity of the rod and the lateral crank throw.
- 12 s — the marked web and all other phased pistons have returned to their initial positions.

## Camera, cinematic mode and controls

As the camera circles reveal the supports below the engine and the far face of the crank webs. Keep the cut rim visible as a real opening. In the normal shot the first throw must have a clear sightline below or between the handrail bars.

Start playback immediately in the saved fixed view. Hold the camera perfectly still until a deliberate camera input. **C / Cinematic** starts a slow 360° orbit around the entire miniature, taking exactly 24 seconds, or two 12-second action loops. Use a stable up vector and a camera phase independent of the wrapped action phase. Keep the complete moving envelope in frame. Start the orbit from the current view with smooth easing, and restore the exact saved composition when Cinematic is switched off.

A deliberate drag or scroll enters manual inspection. Orbit about the same subject and clamp zoom before the near plane cuts the foreground. Return to a steady view on release. **Space** pauses or resumes scene and cinematic time together. **R / Reset View** restores time zero, the opening lens, the saved pose and fixed-camera playback. Treat a wall that obscures the back view as a removable cutaway. Fade the obstructing panel while keeping its daylight occlusion stable. Retain the subject geometry, supporting props and their shadows through the fade.

Put small **CINEMATIC** and **RESET VIEW** controls in the lower right, with keyboard equivalents and a discreet “Click for sound” hint. Fade the controls after about ten seconds of inactivity and wake them on pointer movement or keyboard focus. Keep the title in the browser tab and the picture clear of captions. Let only actual buttons consume pointer events.

## Original sound

Compose a low, restrained original motif, a quiet turning-gear whine and a slow mechanical rub from the loaded gear mesh. Add a little enclosed-steel room resonance. The main diesel is stopped during this turn-over, so leave exhaust pulses and running-engine roar silent.

Generate the score, ambience and effects with Web Audio oscillators, filtered seeded noise and shaped gain envelopes. Start or resume the AudioContext on the first click or tap and join the current scene phase. Place local action cues at the part making the sound and use the rendered camera orientation for stereo position. Fit the complete musical phrase into the 12 s action loop using whole bars. Repeat that score twice during each cinematic circuit. Crossfade noise beds at their boundary. Pause or reset the audio transport with the scene, allow a short gain ramp to prevent clicks, and do not create a second set of voices after a reset. Log sound activation and timestamped action cues once per actual event, never once per animation frame.

## Rendered checks

**Opening-frame check.** At thumbnail size recognise the green diesel, bronze pump and bright hatch ladder. At full size match the removed cover to the crankcase opening. The additional pipes must leave a visible window around the marked piston at its top and bottom positions.

Capture the fixed opening frame with the interface faded, before using zoom or Cinematic. At a 480 × 270 thumbnail, identify the subject and the two supporting shapes named in the check above. At 1280 × 720 verify that at least three specified objects from each of the first five groups can be picked out in that same shot. During the orbit, check all five items in each of the six groups, their contact with the set, and their clearance from the animated subject. If an area reads as bare flooring, a blank wall or a closed box when its furnishings should be visible, re-stage the pieces, open the shelving or improve the daylight, then render and inspect the fixed shot again.

A marked piston should dwell briefly near top dead centre while its crank keeps moving. All rod ends must stay joined to their pins, and the moving webs must clear the cut casing, the inspection cover rim and the walkway throughout.

Scrub a marked throw through top dead centre and a quarter turn later. The crank turns steadily while piston displacement per degree changes. Inspect the two rod bearings and clearances to the casing lip in both poses. No worker or loose cover should enter the mechanism.

You must test the actual rendered HTML in **local headed Chromium**, using browser MCP or Playwright with a visible browser. Open the file directly from disk. Disable network access before reload and watch for page errors, missing resources, shader compile failures and WebGL errors. Wait for a painted frame. Inspect the composition at 1280 × 720 and at a portrait size such as 390 × 844. Verify the original shot stays still while the subject moves, all important shapes fit, and a foreground control never obscures the action after fading.

Inspect the three reference states above and watch a complete 12 s action cycle. Compare fixed-camera renders at 0 and 12 s under identical conditions, then inspect one frame on either side of the seam to catch a repeated frame, velocity jump or flickering surface. A paused test clock may expose exact times to the browser tools. Run **Cinematic** for its full 24 s circuit, inspect the back quarter and check that it passes the starting azimuth once. Exercise pause/resume, a manual inspection, Cinematic exit and Reset View. After the first click, check event logs against the visible actions and make sure a second click does not start a duplicate soundtrack. Correct visible failures and repeat the affected check. Claim only checks actually observed.

## Single-file HTML delivery

Draw everything in code, including reflections, environment, textures, markings, geometry, light and sound. You may use any rendering library or native browser graphics API, with the complete runtime, shaders, styles and dependencies embedded in the delivered HTML. Generate all visual and audio assets at runtime from code. Exclude CDNs, URL imports, network fetches, downloaded fonts and prebuilt images, HDRIs, models or recordings, including base64 copies. Keep procedurally generated detail repeatable with a fixed seed. Render at antialiased display resolution with a full-window canvas. Keep materials continuous on resize and exclude pixelation, dithering filters, watermarks and postprocessing that obscures the miniature.

Deliver only the complete, offline HTML source beginning with `<!doctype html>` and ending with `</html>`, with zero startup console errors.

DO NOT TOUCH OR LOOK AT ANY FILES OUTSIDE THIS WORKSPACE OR IN ANY OTHER DSH WORKSPACES. DO NOT READ OR COPY CODE FROM ANY OTHER WORKSPACES.