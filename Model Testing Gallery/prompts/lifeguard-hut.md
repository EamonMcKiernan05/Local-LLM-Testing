# Lifeguard Hut

Create one complete, self-contained HTML file rendering **Lifeguard Hut** as a photorealistic, real-time 3D miniature in daylight. Open on the fixed composition described below. Build the entire scene in code. Use the suggested dimensions as modelling targets and keep proportions, material scale and clearances consistent from every angle.

DO NOT TOUCH OR LOOK AT ANY FILES OUTSIDE THIS WORKSPACE OR IN ANY OTHER DSH WORKSPACES. DO NOT READ OR COPY CODE FROM ANY OTHER WORKSPACES. 

## Furnish the scene

Set the raised hut on a beach with a patrol store behind the dunes and a real access boardwalk. The breaker still owns the seaward foreground. Dress the strand line and landward half densely enough that the hut belongs to a stretch of coast.

Build all six groups below as part of the miniature. In the fixed opening shot, show the first five in overlapping foreground, middle-distance and background layers. Give each a recognisable silhouette. Use the last group to furnish the reverse side seen during the orbit. Place the dominant subject and the largest piece in each group before adding material effects. Have every group in place on the first fully rendered frame. Keep the named fittings, stock and loose objects physically present when seen from the side. If the build budget gets tight, simplify repeated meshes and instance stock while retaining the different silhouettes and occupied surfaces.

- **Strand-line foreground.** Place a forked piece of bleached wrack wood, a ribbon of kelp, a small patch of paired footprints, a cluster of broken shell valves, and a length of weathered cork net float above the high wash. Let the wrack follow the beach contour and keep larger items landward of peak swash. Smaller shell flecks remain readable through the same continuous sea surface.

- **Hut porch.** Include a rescue board in two hooks, a pair of long swim fins, a rolled throw line, a shaded binocular shelf, and a weather slate with chalk in a trough. Put the board along the landward rail. Angle the fins below it and leave the guard, open shutter and access steps in the original view.

- **Patrol store.** Model a low salt-bleached shed, a wheeled beach stretcher secured in a recess, a bank of numbered storage cubbies, a flagged patrol marker rack, and a stack of folded shade screens. Set the smaller shed at the foot of the dune and keep its door open to reveal the packed recess. Stow the flags furled and still.

- **Public access.** Build a timber boardwalk, a worn boardwalk bench, a station map in a weatherproof case, a bicycle hoop with a parked bicycle, and a sand fence with staggered slats. Run the boardwalk toward the hut without crossing its beach steps. Bank sand between the slats and show a well-used path through the fence.

- **Headland beyond.** Show a low cliff shelf, a white navigation daymark, a recess of small beach cabins, two wind-shaped trees, and a short line of offshore rock teeth. Use receding sizes and gentler contrast for the cabins. Any offshore rock emerges from the original single sea surface, and the horizon stays continuous behind it.

- **Under and behind the hut.** Include a lattice of cross-braces, a padlocked sand-toy return bin, a short rack of broad sand rakes, a spare folded step section, and a post-mounted boot brush. Store the items under the dry rear half of the deck. Leave the two original front posts isolated where the moving water wraps their bases.

**Evidence of use.** Leave a pair of small striped sandals on the landward boardwalk and a folded sunhat on the public bench. A patch of older footprints passes the boot brush and disappears in the dry sand. Keep this scale information above the wash, where the new shore furniture cannot intersect the breaking wave. Ground any supporting figures or parked equipment at their actual contact points. Keep additional activity within the original closed loop.

## Fixed camera and composition

Build a raised timber lifeguard hut on a narrow cross-section of sandy beach. Look from the seaward side toward an open shutter and a seated guard, with the access steps in profile. Set the hut just above the wet-sand line and leave the near third of the frame for a single breaking wave.

Use a 26° elevated orthographic shot from an angle to the shoreline. Let the diagonal swash line pass below the steps so retreat exposes the shape of the beach. Give the terrain or street slice a readable cut edge. Preserve a narrow border outside the populated site. Compose for 16:9 and preserve the full shot when the window is resized.

Build an approximately 8 m strip of beach from a shallow offshore trough through the swash zone to the higher sand behind the hut. Give the steps flat treads founded in dry sand and plant the front pair of hut posts in reach of the strongest swash. Put the guard, folded towel and rescue float in shade inside the open shutter.

Keep parallel edges parallel. Fit the orthographic vertical span from the projected bounds of the complete slice at the specified elevation. Save the resulting span, target and camera quaternion as the reset pose. Compose the full 16:9 picture first. On a narrow screen reserve the missing aspect space outside the populated 16:9 composition. Keep the same sightline, contact points and cut edges visible.

Fit the populated footprint close to the opening frame, roughly 82–90% of its limiting dimension at 16:9, with a narrow border outside the set. Hold the prescribed camera angle and the subject’s apparent size. Bring adjacent scenery inward, step down tall foreground props, or place the next bay through a real opening if all the stock initially forces a wider lens. Reserve clear space for the specified action, sightline and paths. Group the perimeter stock at multiple heights. Shape the ground in steps and connect the foreground to its wider setting with the named path, structure or terrain. Let distant forms overlap while keeping a gap behind the main moving silhouette. Use daylight and smaller object scale to keep the far layer subordinate. Use instanced meshes and varied profiles for repeated stock while preserving the six distinct groups.

## Geometry, supports and surroundings

Construct the hut with lapped boards, salt-stained bolt heads, a rescue float on two hooks and sand banked around the landward posts. Carry the shore as a gently sloping solid surface beneath one fixed, connected sea mesh extending through the terrain past the maximum run-up.

Compute wet-sand and foam masks from the signed difference between wave and beach height. Use a narrow smooth transition at the contact line to keep tiny cracks from flashing. Keep all visible liquid in one fixed, connected mesh or volume. Put surface effects on that object and keep its boundary sealed against the enclosing geometry, with zero visible gaps at the edges or across the water itself.

Construct the roof with an actual overhang and support the deck on cross-braced posts. Continue sand below the whole water footprint. Subdivide the shallow-water section finely across the cross-shore direction, keeping adjacent vertices shared. Draw crest and foam within that same surface material. Shape the cut edges of the terrain and water so the cross-section reads as one coastal slice.

## Materials and surface detail

Build dry sand with fine ripples, damp sand with broader dark patches and compacted sand around post bases. Fix shell flecks and heel prints to static ground. Let the changing water depth expose them during retreat. Restrict salt whitening on the hut to exposed edges above the tide.

Keep separate the colour transmitted through the water, what the surface reflects and the light that is blocked by nearby scenery. Use a fixed coordinate frame for the large-scale water shape. Estimate local depth from the actual submerged support geometry. Increase absorption with path length, blend reflections with the viewing angle and keep the reflected horizon consistent with the main shot. Check a shallow or obstructed patch alongside open water to verify that the surface still meets objects through full wave displacement and that a reflection can be interrupted by real geometry. For the air-to-water interface, an index near 1.33 gives roughly 2% reflection head-on and a much stronger sky reflection near grazing incidence. Let this angle response and local depth determine the final balance.

## Water and its boundaries

Use one water mesh at a fixed transform for the offshore swell, breaker and thin run-up. Extend it landward beneath the beach past the highest possible swash. Compute the wet boundary against the actual beach height, filter it at subpixel width and derive foam on the water material. A separate fixed dampness mask on the sand may darken the retreat zone. Inspect the full width of the receding front for cracks between water bands or a dark shore outline.

## Daylight and reflections

Use strong late-morning sun over the water and blue skylight under the hut. Let the sun catch a narrow line along the wave crest, with shallower water revealing the sand. Store dampness and reflected sky on the beach in shore coordinates so drainage leaves a darker strip behind the swash.

Place the late-morning sun seaward so the crest sparkles without losing the shallow sand underneath. Let each post interrupt both reflected sky and the dark band of water touching its base. Fixed step shadows should cross the damp beach, while water glint travels over them.

Work in linear light. Give the sun a finite angular size and use the stated openings, roof or outdoor sky to shape the daylight. Where direct sun is specified, let shadow edges sharpen near their caster and widen with distance. Use restrained contact darkening only at real joins. Match the generated outside world in reflections to the direction and colour of the actual daylight. Lock exposure and white balance for the full loop and orbit, then tone-map once for display.

## Motion, contacts and timing

Over 16 seconds send two low wave fronts toward shore, slow and steepen them over the shallows, and dissolve foam on the same water material as they run up and retreat. Match phases at the loop boundary. Keep foam off the dry sand above maximum reach.

Show two crests at eight-second spacing inside the 16 s loop. Shape travel time with local depth, steepen the leading face and let a thin tongue run up the continuous beach before retreat. Use cycle-bounded wetness memory behind the moving edge and an anchored seeded foam pattern advected with the swash. At the deepest retreat keep the mesh overlapped beneath the beach.

Drive shoaling, local normal, foam age and wet-sand tint from a common cross-shore coordinate with phase offset along the beach. Freeze a longshore slice and inspect the silhouette of the shoreline between neighbouring mesh columns.

Think of a shoreline cross-section as a function of cross-shore distance and repeating crest phase. Use lower propagation speed and a shorter crest spacing as the water becomes shallow. A spatial phase based on travel time through depth keeps adjacent wave bands continuous. Check the steepest local slope for mesh fold-over and reduce horizontal displacement there if needed. Let a damp-sand history depend on the most recent analytic run-up within the repeating cycle. Resetting or inspecting a time out of order must restore the same wet strip and foam age.

Use a single deterministic elapsed-time source. Evaluate the action with u = (elapsed modulo 16) / 16. Bind transforms, deformation, material phase and event timing to that value. Evaluate each pose directly or replay a precomputed periodic solution. Pausing or throttling the tab must not introduce integration drift. At the wrap, match both pose and velocity, including child transforms and shader normals. An endpoint reached at nonzero speed continues into the next frame without an extra hold.

## Three frames to design around

- At first run-up — the swash wraps the foremost post and the crest highlights seen offshore are thinning.
- At retreat — the beach is exposed between hut and sea, darker along the recent waterline.
- Eight seconds later — a second crest crosses the same sloping profile and again breaks into swash.

## Camera, cinematic mode and controls

During the orbit expose the wet-to-dry transition under the steps and the front-post contact from the landward side. From the seaward angle keep the foreground breaker separate from the hut shutters. Maintain a level horizon and enough space around the beach cut edge.

Start playback immediately in the saved fixed view. Hold the camera perfectly still until a deliberate camera input. **C / Cinematic** starts a slow 360° orbit around the entire miniature, taking exactly 32 seconds, or two 16-second action loops. Use a stable up vector and a camera phase independent of the wrapped action phase. Keep the complete moving envelope in frame. Start the orbit from the current view with smooth easing, and restore the exact saved composition when Cinematic is switched off.

A deliberate drag or scroll enters manual inspection. Orbit about the same subject and clamp zoom before the near plane cuts the foreground. Return to a steady view on release. **Space** pauses or resumes scene and cinematic time together. **R / Reset View** restores time zero, the opening lens, the saved pose and fixed-camera playback. Place the orbit outside the full terrain footprint, with a small elevation change if a foreground structure would otherwise hide the subject for an entire quadrant. Keep physical occlusion for ordinary passes behind posts or scenery. Anchor the horizon to the world.

Put small **CINEMATIC** and **RESET VIEW** controls in the lower right, with keyboard equivalents and a discreet “Click for sound” hint. Fade the controls after about ten seconds of inactivity and wake them on pointer movement or keyboard focus. Keep the title in the browser tab and the picture clear of captions. Let only actual buttons consume pointer events.

## Original sound

Write a gentle, original coastal melody. Layer filtered noise that swells at each breaker, a shorter sandy hiss as the sheet retreats and shaded timber creaks low in the mix. Keep both surf events spatially tied to the beach, with soft tails continuous through the seam.

Generate the score, ambience and effects with Web Audio oscillators, filtered seeded noise and shaped gain envelopes. Start or resume the AudioContext on the first click or tap and join the current scene phase. Place local action cues at the part making the sound and use the rendered camera orientation for stereo position. Fit the complete musical phrase into the 16 s action loop using whole bars. Repeat that score twice during each cinematic circuit. Crossfade noise beds at their boundary. Pause or reset the audio transport with the scene, allow a short gain ramp to prevent clicks, and do not create a second set of voices after a reset. Log sound activation and timestamped action cues once per actual event, never once per animation frame.

## Rendered checks

**Opening-frame check.** In the opening shot see the wave, porch rescue board and dune boardwalk as three depth layers. At full size pick out the patrol kit through the store opening. At maximum run-up confirm the foreground water is continuous around the posts and never splits at the distant rocks.

Capture the fixed opening frame with the interface faded, before using zoom or Cinematic. At a 480 × 270 thumbnail, identify the subject and the two supporting shapes named in the check above. At 1280 × 720 verify that at least three specified objects from each of the first five groups can be picked out in that same shot. During the orbit, check all five items in each of the six groups, their contact with the set, and their clearance from the animated subject. If an area reads as bare flooring, a blank wall or a closed box when its furnishings should be visible, re-stage the pieces, open the shelving or improve the daylight, then render and inspect the fixed shot again.

At low water there should be a clean, continuous wet shoreline. At high water the foremost posts should interrupt the surface and pick up a dark contact line. No seam should appear where the rolling wave becomes a thin film of swash.

Pause at maximum run-up and maximum retreat. Trace the shoreline around both posts and across the whole slice at grazing incidence. Foam must stay within the active wash, exposed sand should remain a continuous slope and no straight join should betray the transition from incoming swell to shallow swash.

You must test the actual rendered HTML in **local headed Chromium**, using browser MCP or Playwright with a visible browser. Open the file directly from disk. Disable network access before reload and watch for page errors, missing resources, shader compile failures and WebGL errors. Wait for a painted frame. Inspect the composition at 1280 × 720 and at a portrait size such as 390 × 844. Verify the original shot stays still while the subject moves, all important shapes fit, and a foreground control never obscures the action after fading.

Inspect the three reference states above and watch a complete 16 s action cycle. Compare fixed-camera renders at 0 and 16 s under identical conditions, then inspect one frame on either side of the seam to catch a repeated frame, velocity jump or flickering surface. A paused test clock may expose exact times to the browser tools. Run **Cinematic** for its full 32 s circuit, inspect the back quarter and check that it passes the starting azimuth once. Exercise pause/resume, a manual inspection, Cinematic exit and Reset View. After the first click, check event logs against the visible actions and make sure a second click does not start a duplicate soundtrack. Correct visible failures and repeat the affected check. Claim only checks actually observed.

## Single-file HTML delivery

Draw everything in code, including reflections, environment, textures, markings, geometry, light and sound. You may use any rendering library or native browser graphics API, with the complete runtime, shaders, styles and dependencies embedded in the delivered HTML. Generate all visual and audio assets at runtime from code. Exclude CDNs, URL imports, network fetches, downloaded fonts and prebuilt images, HDRIs, models or recordings, including base64 copies. Keep procedurally generated detail repeatable with a fixed seed. Render at antialiased display resolution with a full-window canvas. Keep materials continuous on resize and exclude pixelation, dithering filters, watermarks and postprocessing that obscures the miniature.

Deliver only the complete, offline HTML source beginning with `<!doctype html>` and ending with `</html>`, with zero startup console errors.

DO NOT TOUCH OR LOOK AT ANY FILES OUTSIDE THIS WORKSPACE OR IN ANY OTHER DSH WORKSPACES. DO NOT READ OR COPY CODE FROM ANY OTHER WORKSPACES.