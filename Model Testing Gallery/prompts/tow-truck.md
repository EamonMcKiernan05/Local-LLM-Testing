# Tow Truck

Create one complete, self-contained HTML file rendering **Tow Truck** as a photorealistic, real-time 3D miniature in daylight. Open on the fixed composition described below. Build the entire scene in code. Use the suggested dimensions as modelling targets and keep proportions, material scale and clearances consistent from every angle.

## Furnish the scene

Give the snowy roadside a reason to exist around the recovery. The truck and silver car are parked in a pull-off near a grit hut and a switchback retaining wall. A small spread of recovery kit belongs beside the driver, leaving the tensioned tyre strap and bed gap clear.

Build all six groups below as part of the miniature. In the fixed opening shot, show the first five in overlapping foreground, middle-distance and background layers. Give each a recognisable silhouette. Use the last group to furnish the reverse side seen during the orbit. Place the dominant subject and the largest piece in each group before adding material effects. Have every group in place on the first fully rendered frame. Keep the named fittings, stock and loose objects physically present when seen from the side. If the build budget gets tight, simplify repeated meshes and instance stock while retaining the different silhouettes and occupied surfaces.

- **Near road shoulder.** Place a reflective warning triangle on feet, a ploughed snow berm, a short shovel with a D-handle, a coiled length of unused webbing, and a compact grit scoop beside an open dry bin. Put the warning triangle upstream of the vehicles and settle its feet into grit. Keep the shovel and webbing in the pull-off beyond the driver's boots.

- **Truck-side service locker.** Include an open locker with lined compartments, a pair of spare wheel chocks, a soft shackle in a mesh pocket, a folded recovery blanket, and a sealed work lamp with a carrying handle. Lower the locker lid into a fixed shelf. Keep this stock visually separate from the straps actually holding the vehicle on the bed.

- **Road maintenance hut.** Model a timber grit hut with a sloping roof, a vented salt bin, a wall hook holding a snow pusher, a stock of striped marker wands, and a slatted bench under the eave. Drift dry snow behind the hut and let its windward door stay accessible. The eave and red-tipped wands should show above the rear bed corner.

- **Hillside infrastructure.** Build a bend of crash barrier, a stone retaining wall with weep holes, two tall snow poles, a metal gate to a farm track, and a grassed bank with exposed rock ribs. Lead the barrier from the truck's cab into the curve. Leave open space between the posts at strap height so the driver's hand is easy to see.

- **Beyond the switchback.** Show a lower terraced lane, a slate-roofed farm outbuilding, a small stand of winter conifers, a line of stone boundary posts, and a pale ridge under the clear sky. Show the lane reappearing at a lower elevation. Give the outbuilding a visible gable return, quieter in colour than the recovery truck.

- **Bed and far-side return.** Include a slide-out rigging drawer closed in its runners, an underbed roller fairlead, a side marker lamp cluster, a perforated step, and a spare sling in a vented carrier. Attach all five to the locked truck structure. The orbit should show the fairlead and cylinder but preserve a sliver of daylight through the bed-to-frame gap.

**Evidence of use.** Make the end of one used strap show a faded stitched maker's band also present on a spare in the service locker. Let one short run of boot marks link the open locker to the driver's planted position at the wheel. The signs, markers and snow poles establish the road without moving traffic. Ground any supporting figures or parked equipment at their actual contact points. Keep additional activity within the original closed loop.

## Fixed camera and composition

Set a yellow recovery truck on a sliver of snowy hillside road under a clear winter sky. A small silver estate car is already secured to its tilted bed. Face the camera toward the open passenger side, showing bed angle, strap routing, a tyre track in the grit and the driver checking the rear corner.

Use a 27° elevated orthographic view. Keep the truck's grille and rear loading edge inside the same diagonal strip of road, with a clean backdrop behind the straps. Give the terrain or street slice a readable cut edge. Preserve a narrow border outside the populated site. Compose for 16:9 and preserve the full shot when the window is resized.

Crop a winter hillside road to reveal a cleared tyre path, a bank of ploughed snow and one darker salted strip beneath the truck. Leave the loaded bed tilted and locked, with its rear edge still clear of the road. Set the driver beside the wheel strap on the open side. Keep the pale snow behind the darker webbing to separate the moving tab.

Keep parallel edges parallel. Fit the orthographic vertical span from the projected bounds of the complete slice at the specified elevation. Save the resulting span, target and camera quaternion as the reset pose. Compose the full 16:9 picture first. On a narrow screen reserve the missing aspect space outside the populated 16:9 composition. Keep the same sightline, contact points and cut edges visible.

Fit the populated footprint close to the opening frame, roughly 82–90% of its limiting dimension at 16:9, with a narrow border outside the set. Hold the prescribed camera angle and the subject’s apparent size. Bring adjacent scenery inward, step down tall foreground props, or place the next bay through a real opening if all the stock initially forces a wider lens. Reserve clear space for the specified action, sightline and paths. Group the perimeter stock at multiple heights. Shape the ground in steps and connect the foreground to its wider setting with the named path, structure or terrain. Let distant forms overlap while keeping a gap behind the main moving silhouette. Use daylight and smaller object scale to keep the far layer subordinate. Use instanced meshes and varied profiles for repeated stock while preserving the six distinct groups.

## Geometry, supports and surroundings

Build a recognisable hydraulic tilt frame with separate cylinder and rod, perforated bed rails, softened tyre sidewalls and four straps crossing the tyres into bed slots. Pack snow into the sheltered tread and behind the wheel chocks. Generate the dirty wheel track as depressions in one continuous road mesh.

Assign snow accumulation from upward-facing normals and local shelter. Couple tread impressions to wheel width and axle spacing so their size agrees with the truck.

Build the fixed bed pivot, subframe, tilted bed, cylinder tube and exposed rod as separate parts with joined pin eyes. Route the straps over the tyre tread to real anchor slots. Seat the four wheels and chocks on the tilted bed plane. Reserve a short free span for the driver's gloved hand and a separate loose end at the buckle.

## Materials and surface detail

Give salt residue a light dry fringe above the dirty tyre line. Flatten tyre rubber where the loads rest and compact snow under the standing person's boots. Use a tight woven pattern across the strap width, a dull zinc buckle and a broad clear coat reflection on the yellow cab. The wet asphalt is a stationary material film.

Model the main ground relief as a continuous solid through the visible cut edge. Place debris, roots, footings and depressions using the actual sampled height and slope of that solid. Use broad variations in sediment, dust, snow or soil before introducing fine grain. Give fine surface detail a filter based on its projected footprint. Preserve any nearby track, impression or bedding direction around foreground obstacles. In the side orbit the bottom edges of stones and the soles of resting objects should still meet the ground without a visible dark outline encircling them. Choose ground samples fine enough to resolve the narrowest visible impression or support contact. Use material detail below that scale and verify the silhouette of the biggest depression from a low orbit angle.

## Daylight and reflections

Use low, bright winter sun from camera right, with a broad blue sky fill under the bed. Retain texture in the pale snow. Wet salted asphalt should carry a low blurred reflection of the yellow cab, while the dry road shoulder stays coarse and light.

Let blue sky illuminate the space between bed and truck frame, while direct winter sun picks out the upper edge of the loaded car. Retain texture in the brightest snowbank. Angle the road reflection so the cab appears only on damp dark asphalt.

Work in linear light. Give the sun a finite angular size and use the stated openings, roof or outdoor sky to shape the daylight. Where direct sun is specified, let shadow edges sharpen near their caster and widen with distance. Use restrained contact darkening only at real joins. Match the generated outside world in reflections to the direction and colour of the actual daylight. Lock exposure and white balance for the full loop and orbit, then tone-map once for display.

## Motion, contacts and timing

The truck, car and bed stay locked. Animate the driver pulling gently on one tensioned strap and releasing over eight seconds. Pin both strap ends and deform only the short free span. Give the free tab a delayed settling movement that repeats cleanly.

Over 8 s use one gentle test pull and release. Keep the over-tyre load-bearing strap fixed along its contact arc. Bow just the accessible span from the ratchet to the glove with pinned endpoints, and give the free tab a small, delayed periodic settle. Lock the bed pivot, cylinder extension, chocks and all wheel transforms.

Parameterise each strap by distance along a centreline with a transported width direction. Preserve webbing width around the tread and take the strap over its surface to the anchor, preventing the far edge cutting diagonally through rubber.

Construct the deforming item in its rest configuration, tag its attachment region and let deformation decay smoothly to zero there. Sample the remaining shape from a closed, deterministic phase. Preserve approximate length along the surface even when the projected shape shortens. Recompute tangents or surface normals after bending so the highlights and cast shadow describe the same shape as the silhouette. Give the nearest obstacles simple collision surfaces in the same space. Check the moving edge halfway between the obvious end poses, where maximum bowing can occur.

Use a single deterministic elapsed-time source. Evaluate the action with u = (elapsed modulo 8) / 8. Bind transforms, deformation, material phase and event timing to that value. Evaluate each pose directly or replay a precomputed periodic solution. Pausing or throttling the tab must not introduce integration drift. At the wrap, match both pose and velocity, including child transforms and shader normals. An endpoint reached at nonzero speed continues into the next frame without an extra hold.

## Three frames to design around

- 0 s — see the glove resting near the taut webbing and the folded free tab beside the buckle.
- 4 s — at full test pull, the tab bows clear of the tyre while both load anchors remain seated.
- 8 s — the short tail has settled and the same strip of sky remains visible below the locked bed.

## Camera, cinematic mode and controls

The orbit should show the open space around the cylinder, the two ends of the chosen strap and the wheel contact when seen from the uphill side. Avoid passing low through the snowbank. The fixed view should still separate glove, buckle and wheel spokes.

Start playback immediately in the saved fixed view. Hold the camera perfectly still until a deliberate camera input. **C / Cinematic** starts a slow 360° orbit around the entire miniature, taking exactly 16 seconds, or two 8-second action loops. Use a stable up vector and a camera phase independent of the wrapped action phase. Keep the complete moving envelope in frame. Start the orbit from the current view with smooth easing, and restore the exact saved composition when Cinematic is switched off.

A deliberate drag or scroll enters manual inspection. Orbit about the same subject and clamp zoom before the near plane cuts the foreground. Return to a steady view on release. **Space** pauses or resumes scene and cinematic time together. **R / Reset View** restores time zero, the opening lens, the saved pose and fixed-camera playback. Place the orbit outside the full terrain footprint, with a small elevation change if a foreground structure would otherwise hide the subject for an entire quadrant. Keep physical occlusion for ordinary passes behind posts or scenery. Anchor the horizon to the world.

Put small **CINEMATIC** and **RESET VIEW** controls in the lower right, with keyboard equivalents and a discreet “Click for sound” hint. Fade the controls after about ten seconds of inactivity and wake them on pointer movement or keyboard focus. Keep the title in the browser tab and the picture clear of captions. Let only actual buttons consume pointer events.

## Original sound

Use a warm restrained melody against faint winter air. Add a short woven-webbing rub as the glove pulls, a muted buckle tick as it settles and no hydraulic sound. Both vehicles are parked. Keep footsteps out of the cycle since the driver holds a planted stance.

Generate the score, ambience and effects with Web Audio oscillators, filtered seeded noise and shaped gain envelopes. Start or resume the AudioContext on the first click or tap and join the current scene phase. Place local action cues at the part making the sound and use the rendered camera orientation for stereo position. Fit the complete musical phrase into the 8 s action loop using whole bars. Repeat that score twice during each cinematic circuit. Crossfade noise beds at their boundary. Pause or reset the audio transport with the scene, allow a short gain ramp to prevent clicks, and do not create a second set of voices after a reset. Log sound activation and timestamped action cues once per actual event, never once per animation frame.

## Rendered checks

**Opening-frame check.** In the still recognise the yellow truck, grit hut and lower farm lane. At full resolution trace the strap from glove to anchor without confusing it with the spare coil on the ground. The triangle, snowbank and farm gate must stay still throughout the driver's pull.

Capture the fixed opening frame with the interface faded, before using zoom or Cinematic. At a 480 × 270 thumbnail, identify the subject and the two supporting shapes named in the check above. At 1280 × 720 verify that at least three specified objects from each of the first five groups can be picked out in that same shot. During the orbit, check all five items in each of the six groups, their contact with the set, and their clearance from the animated subject. If an area reads as bare flooring, a blank wall or a closed box when its furnishings should be visible, re-stage the pieces, open the shelving or improve the daylight, then render and inspect the fixed shot again.

Keep daylight visible through the gap between bed and chassis. At full reach the glove should close around the strap, never the tyre. The near straps should darken where they touch the tread and clear the visible alloy spokes.

At full pull follow both anchors and inspect the glove on the strap and the strap above the alloy spokes. At release check the free tab against the bed rail and the shadow below the cylinder. The cab reflection and tyre impressions remain fixed while the small tab settles.

You must test the actual rendered HTML in **local headed Chromium**, using browser MCP or Playwright with a visible browser. Open the file directly from disk. Disable network access before reload and watch for page errors, missing resources, shader compile failures and WebGL errors. Wait for a painted frame. Inspect the composition at 1280 × 720 and at a portrait size such as 390 × 844. Verify the original shot stays still while the subject moves, all important shapes fit, and a foreground control never obscures the action after fading.

Inspect the three reference states above and watch a complete 8 s action cycle. Compare fixed-camera renders at 0 and 8 s under identical conditions, then inspect one frame on either side of the seam to catch a repeated frame, velocity jump or flickering surface. A paused test clock may expose exact times to the browser tools. Run **Cinematic** for its full 16 s circuit, inspect the back quarter and check that it passes the starting azimuth once. Exercise pause/resume, a manual inspection, Cinematic exit and Reset View. After the first click, check event logs against the visible actions and make sure a second click does not start a duplicate soundtrack. Correct visible failures and repeat the affected check. Claim only checks actually observed.

## Single-file HTML delivery

Draw everything in code, including reflections, environment, textures, markings, geometry, light and sound. You may use any rendering library or native browser graphics API, with the complete runtime, shaders, styles and dependencies embedded in the delivered HTML. Generate all visual and audio assets at runtime from code. Exclude CDNs, URL imports, network fetches, downloaded fonts and prebuilt images, HDRIs, models or recordings, including base64 copies. Keep procedurally generated detail repeatable with a fixed seed. Render at antialiased display resolution with a full-window canvas. Keep materials continuous on resize and exclude pixelation, dithering filters, watermarks and postprocessing that obscures the miniature.

Deliver only the complete, offline HTML source beginning with `<!doctype html>` and ending with `</html>`, with zero startup console errors.