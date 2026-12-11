# Greenhouse

Create one complete, self-contained HTML file rendering **Greenhouse** as a photorealistic, real-time 3D miniature in daylight. Open on the fixed composition described below. Build the entire scene in code. Use the suggested dimensions as modelling targets and keep proportions, material scale and clearances consistent from every angle.

## Furnish the scene

Make this one working bay of a municipal nursery. The vent opens above an occupied propagation bench, with a potting sink at one end, a stepped wall of young plants at the other, and a second greenhouse roof seen through the gable.

Build all six groups below as part of the miniature. In the fixed opening shot, show the first five in overlapping foreground, middle-distance and background layers. Give each a recognisable silhouette. Use the last group to furnish the reverse side seen during the orbit. Place the dominant subject and the largest piece in each group before adding material effects. Have every group in place on the first fully rendered frame. Keep the named fittings, stock and loose objects physically present when seen from the side. If the build budget gets tight, simplify repeated meshes and instance stock while retaining the different silhouettes and occupied surfaces.

- **Path entrance.** Place a coconut-fibre door mat, a narrow barrow of empty pots, a boot brush fixed to a board, a bag of grit with a folded seam, and a slatted wooden duckboard. Carry the brick path between these items toward the gardener. Give the grit bag a broad, settled base and leave the handle's working space empty.

- **Propagation bench.** Include a divided tray of young cuttings, a lidded clear propagator with vent discs, a block of handwritten plant labels, a dibber with a bulb handle, and a roll of twine on a spike. Stage a progression from bare cells through rooted cuttings to established leaves. Keep the clear propagator on the low end of the bench so the moving vent stays visible.

- **Potting return.** Model a dry stoneware potting sink, a short potting sieve, a scoop in a compost bin, a nest of terracotta saucers, and a hanging bristle brush. Let sieved soil form a dark crescent underneath the mesh. Put pots of matching diameter on the saucer shelf and leave the clay rims visible.

- **High staging.** Build a tiered iron plant stand, a row of different pelargonium cultivars, an espaliered climber on wires, a hanging coir basket, and a pair of seed trays on a warming mat. Vary the silhouettes and leaf sizes across the tiers. Reserve clean sky behind the vent triangle and keep long stems away from its opening edge.

- **Through the gable.** Show a gravel nursery path, a row of wooden cold frames, a neighbouring greenhouse ridge, a brick boundary pier, and a clipped yew beyond the gate. Lift one cold-frame lid into a fixed position on its prop. Break the repetition of roof bars with the dark yew and the lower frames.

- **Below the benches.** Include a coiled irrigation hose on a hook, a rack of clay drainage crocks, a wheeled soil tub, a shelf of stacked fibre pots, and a lidded tin of seed envelopes. Seat all containers on boards above the damp floor. Expose different underside heights during the orbit and keep the actuator mount and gardener's shoes unobstructed.

**Evidence of use.** Trace one plant variety from the handwritten label in the cutting tray to a larger specimen on the high staging. Put one empty terracotta pot in an otherwise occupied group, with a circle of fresh soil beside it. Keep the gardener, handle and moving pane together in the clear part of the gable. Ground any supporting figures or parked equipment at their actual contact points. Keep additional activity within the original closed loop.

## Fixed camera and composition

Cut open one bay of a municipal greenhouse on a bright summer day. Look from the path corner along a potting bench to a gardener checking the roof vent. Let the opened side reveal both the timber staging below and the triangular gap beneath the moving roof pane.

Use a 32° elevated orthographic view across the open gable. Place the vent against a plain patch of sky and keep one sunlit row of pots in front of the frame. Frame the cutaway as one complete miniature. Give exposed floors and walls thickness. Keep the narrow surround outside the built scene. Compose for 16:9 and preserve the full shot when the window is resized.

Arrange a single 3 × 4 m bay with a brick path down one side and a potting bench just below the glazing sill. Leave a maintenance gap under the bench and a clear triangle of sky beyond the vent. Put propagation trays nearest the damp end, terracotta pots in the sunny row and labels tipped toward the gardener.

Keep parallel edges parallel. Fit the orthographic vertical span from the projected bounds of the complete slice at the specified elevation. Save the resulting span, target and camera quaternion as the reset pose. Compose the full 16:9 picture first. On a narrow screen reserve the missing aspect space outside the populated 16:9 composition. Keep the same sightline, contact points and cut edges visible.

Fit the populated footprint close to the opening frame, roughly 82–90% of its limiting dimension at 16:9, with a narrow border outside the set. Hold the prescribed camera angle and the subject’s apparent size. Bring adjacent scenery inward, step down tall foreground props, or place the next bay through a real opening if all the stock initially forces a wider lens. Reserve clear space for the specified action, sightline and paths. Group the perimeter stock at multiple heights. Give storage racks side panels, intermediate shelves and occupied lower levels. Keep daylight strong enough to distinguish their contents. Use instanced meshes and varied profiles for repeated stock while preserving the six distinct groups.

## Geometry, supports and surroundings

Build a galvanised frame with overlapping glass panes seated into glazing bars. Model the opener as a cylinder, rod and short lever attached to the vent. Use three distinct rows of trays, chalky terracotta pots, damp soil and geranium cuttings with real leaf thickness and branching stems.

Give the plants fixed branching seeds. Vary leaf normal and translucency together at the margins, and reserve tiny high-frequency soil detail for the front trays.

Seat each glass pane against putty or a gasket in a capping bar. Sink the lower edges into the gutter channel. Use one continuous hinge axis on the vent and allow space for its leading edge to lift cleanly past the fixed roof overlaps. Fork the geranium stems above nodes, roughen the cut ends and layer leaves by age and height.

## Materials and surface detail

Put mineral deposits at damp pot rims and a darker ring near the soil. Edge-light the thinner leaf margins and give the lower leaf face a broader sheen. Streak the lower glass in the direction of drainage, with cleaner patches around latch height. Keep all mottling attached to its own surface during the orbit.

Make each visible pane a bounded optical surface with an identifiable edge and a physical seat. Resolve the opaque room first, then the transmitted scene and exterior reflection. Count glass thickness once at a shared boundary. Use view-angle reflectance, with modest face-on reflections and stronger ones near grazing angles. Keep opaque mullions and near objects in front of transmitted content. During the side orbit, fall back to an offscreen rendering of the procedural room or analytic scene intersection if a reflected object leaves the screen. Avoid black borders at the viewport edge. A useful starting glass index is about 1.5. Keep clean, face-on panes close to smooth and broaden only the dirty or deliberately frosted regions. Thickness belongs in the scene's length units.

## Daylight and reflections

Put sunlight high behind the roof ridge. The frames cast a repeat of narrow shadows that bends across leaves, the bench and the floor. Let thin leaves transmit a little warm green and make dirty lower glass scatter more light than clean upper panes.

Use the opening vent to interrupt one bar of roof shadow above the bench. Let ribs of leaf tissue transmit slightly less light than the surrounding blade. The triangle of air beyond the vent should preserve sharper sky contrast than the neighbouring dusty pane.

Work in linear light. Give the sun a finite angular size and use the stated openings, roof or outdoor sky to shape the daylight. Where direct sun is specified, let shadow edges sharpen near their caster and widen with distance. Use restrained contact darkening only at real joins. Match the generated outside world in reflections to the direction and colour of the actual daylight. Lock exposure and white balance for the full loop and orbit, then tone-map once for display.

## Motion, contacts and timing

Over 16 seconds the gardener operates a vent-test handle. Open the hinged light by about 15 degrees and return it to its seat. Recompute the rod length and end-pin orientations from the two attachment points. Anchor the handle to its bracket and the gardener's feet to the path.

Drive a smooth 16 s test from closed to about 15° and back. Compute rod extension from pin separation, keep the cylinder casing constant and pivot both ends to the actual line of action. Check that the rod has a visible length inside the barrel at full opening. Keep the gardener's shoes planted and the handle within reach.

Measure the weather seal in the closed pose with the pane at its physical thickness. Put the hinge above the overlap far enough to clear the neighbouring roof bar during the first few degrees of opening.

Build a little working skeleton before dressing the joints. Give every pin a centre, an axis and a parent transform in model units. Evaluate the driving coordinate first, then the dependent links, then hands, sleeves and flexible covers. Use one consistent solution branch at a reversal. Compare fixed lengths at both limits and at two intermediate angles. A link can be the right length in the end poses and still cut through its frame halfway. Size the collision envelope to include the head of a pin, a turned cuff and the thickness of each moving plate.

Use a single deterministic elapsed-time source. Evaluate the action with u = (elapsed modulo 16) / 16. Bind transforms, deformation, material phase and event timing to that value. Evaluate each pose directly or replay a precomputed periodic solution. Pausing or throttling the tab must not introduce integration drift. At the wrap, match both pose and velocity, including child transforms and shader normals. An endpoint reached at nonzero speed continues into the next frame without an extra hold.

## Three frames to design around

- 0 s — a seated roof light shows a dusty overlap and the sun crosses the geranium trays.
- 8 s — a bright 15° wedge opens and the cylinder retains rod overlap.
- 16 s — the pane seats against the same gasket and the gardener's grip returns to the handle.

## Camera, cinematic mode and controls

Round the path side so the viewer can look back under the vent and see the lip that seats against the roof. In the default view separate the pivot from a glazing-bar intersection. Keep the near pots, hand and triangular sky opening visible at once.

Start playback immediately in the saved fixed view. Hold the camera perfectly still until a deliberate camera input. **C / Cinematic** starts a slow 360° orbit around the entire miniature, taking exactly 32 seconds, or two 16-second action loops. Use a stable up vector and a camera phase independent of the wrapped action phase. Keep the complete moving envelope in frame. Start the orbit from the current view with smooth easing, and restore the exact saved composition when Cinematic is switched off.

A deliberate drag or scroll enters manual inspection. Orbit about the same subject and clamp zoom before the near plane cuts the foreground. Return to a steady view on release. **Space** pauses or resumes scene and cinematic time together. **R / Reset View** restores time zero, the opening lens, the saved pose and fixed-camera playback. Treat a wall that obscures the back view as a removable cutaway. Fade the obstructing panel while keeping its daylight occlusion stable. Retain the subject geometry, supporting props and their shadows through the fade.

Put small **CINEMATIC** and **RESET VIEW** controls in the lower right, with keyboard equivalents and a discreet “Click for sound” hint. Fade the controls after about ten seconds of inactivity and wake them on pointer movement or keyboard focus. Keep the title in the browser tab and the picture clear of captions. Let only actual buttons consume pointer events.

## Original sound

Use a soft original mallet-and-string motif. Synthesize light summer air through the vent and a small dry pivot squeak timed to initial motion. Reduce the airy high frequencies as the pane seats. Avoid adding animated mist or wind to explain the audio.

Generate the score, ambience and effects with Web Audio oscillators, filtered seeded noise and shaped gain envelopes. Start or resume the AudioContext on the first click or tap and join the current scene phase. Place local action cues at the part making the sound and use the rendered camera orientation for stereo position. Fit the complete musical phrase into the 16 s action loop using whole bars. Repeat that score twice during each cinematic circuit. Crossfade noise beds at their boundary. Pause or reset the audio transport with the scene, allow a short gain ramp to prevent clicks, and do not create a second set of voices after a reset. Log sound activation and timestamped action cues once per actual event, never once per animation frame.

## Rendered checks

**Opening-frame check.** In the fixed shot identify propagator dome, stepped plants and outdoor cold frames along the same view. At full size follow a cutting from a labelled tray into a larger pot. At maximum vent lift, its gap should still show clear sky between the furnished bays.

Capture the fixed opening frame with the interface faded, before using zoom or Cinematic. At a 480 × 270 thumbnail, identify the subject and the two supporting shapes named in the check above. At 1280 × 720 verify that at least three specified objects from each of the first five groups can be picked out in that same shot. During the orbit, check all five items in each of the six groups, their contact with the set, and their clearance from the animated subject. If an area reads as bare flooring, a blank wall or a closed box when its furnishings should be visible, re-stage the pieces, open the shelving or improve the daylight, then render and inspect the fixed shot again.

At maximum opening, the view through the gap should be brighter than the neighbouring dirty pane. The rod must stay inside its barrel, and no leaf, elbow or frame member should pass through the opening light.

At 0°, halfway and 15°, inspect the opening edge, upper hinge and telescoping joint. Track one bar shadow across an identifiable leaf and onto the bench. Confirm that a pot beneath the gap stays planted and the clear view is actually through the aperture, including from the rear.

You must test the actual rendered HTML in **local headed Chromium**, using browser MCP or Playwright with a visible browser. Open the file directly from disk. Disable network access before reload and watch for page errors, missing resources, shader compile failures and WebGL errors. Wait for a painted frame. Inspect the composition at 1280 × 720 and at a portrait size such as 390 × 844. Verify the original shot stays still while the subject moves, all important shapes fit, and a foreground control never obscures the action after fading.

Inspect the three reference states above and watch a complete 16 s action cycle. Compare fixed-camera renders at 0 and 16 s under identical conditions, then inspect one frame on either side of the seam to catch a repeated frame, velocity jump or flickering surface. A paused test clock may expose exact times to the browser tools. Run **Cinematic** for its full 32 s circuit, inspect the back quarter and check that it passes the starting azimuth once. Exercise pause/resume, a manual inspection, Cinematic exit and Reset View. After the first click, check event logs against the visible actions and make sure a second click does not start a duplicate soundtrack. Correct visible failures and repeat the affected check. Claim only checks actually observed.

## Single-file HTML delivery

Draw everything in code, including reflections, environment, textures, markings, geometry, light and sound. You may use any rendering library or native browser graphics API, with the complete runtime, shaders, styles and dependencies embedded in the delivered HTML. Generate all visual and audio assets at runtime from code. Exclude CDNs, URL imports, network fetches, downloaded fonts and prebuilt images, HDRIs, models or recordings, including base64 copies. Keep procedurally generated detail repeatable with a fixed seed. Render at antialiased display resolution with a full-window canvas. Keep materials continuous on resize and exclude pixelation, dithering filters, watermarks and postprocessing that obscures the miniature.

Deliver only the complete, offline HTML source beginning with `<!doctype html>` and ending with `</html>`, with zero startup console errors.