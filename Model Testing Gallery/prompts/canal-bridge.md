# Canal Bridge

Create one complete, self-contained HTML file rendering **Canal Bridge** as a photorealistic, real-time 3D miniature in daylight. Open on the fixed composition described below. Build the entire scene in code. Use the suggested dimensions as modelling targets and keep proportions, material scale and clearances consistent from every angle.

## Furnish the scene

Make the bridge the hinge between two inhabited canal banks. The keeper's cabin and a terraced brick frontage form unequal bookends to the white lifting structure. Carry the towpath past the bridge into a shallow view along the water.

Build all six groups below as part of the miniature. In the fixed opening shot, show the first five in overlapping foreground, middle-distance and background layers. Give each a recognisable silhouette. Use the last group to furnish the reverse side seen during the orbit. Place the dominant subject and the largest piece in each group before adding material effects. Have every group in place on the first fully rendered frame. Keep the named fittings, stock and loose objects physically present when seen from the side. If the build budget gets tight, simplify repeated meshes and instance stock while retaining the different silhouettes and occupied surfaces.

- **Near towpath corner.** Place a bike stand with one spare bicycle, a timber bench with iron feet, a mooring ring set low in the wall, a black-and-white verge post, and a stepped paving repair around a drain. Keep the waiting cyclist at the original barrier. Let the stationary spare bicycle lean against its own rail and show the drain below the seat.

- **Bridge approach.** Include a barrier pedestal, a rack of reflective markers, a slotted gate receiver, a small signal housing on a post, and a fixed depth gauge on the abutment. Put these at two different heights so the raised leaf and rocker remain easy to trace. The gauge continues toward the same canal surface below the deck.

- **Keeper's cabin.** Model a glazed corner bay, a tilted instrument desk, a wall peg with a raincoat, a shallow shelf of logbooks, and a stove flue with a cap. Set the cabin slightly back from the bearings and leave its door ajar. Catch the desk edge in daylight and reveal the raincoat and books through the glazing.

- **Opposite bank.** Build a narrow gabled brick house, a lower workshop with a loading door, a flight of canal steps, a wall-mounted boat hook, and a window box above the steps. Let the steps disappear into the continuous water. Give each frontage a door recess and a roof return so its reflection and oblique orbit both show depth.

- **Downstream view.** Show a shallow-arched footbridge in the distance, a row of pollarded trees, a narrow garden gate, an old mooring pile, and a low fence dividing the gardens. Keep this second, fixed bridge smaller and duller than the lifting span. Frame a patch of the canal through its arch under the same daylight.

- **Behind the mechanism.** Include a bolted access hatch, a red handwheel on a fixed pedestal, a ladder down the lockable service pit, a grease cabinet, and a braced maintenance platform. Fit these around the actual clearance needed behind the moving counterweight. From the rear orbit the platform should lead to the bearings, with nothing in the leaf's sweep.

**Evidence of use.** Add a stationary resident at the far workshop door lifting a folded crate onto the sill. Scale the figure against the canal steps and reserve the foreground for the waiting cyclist and keeper. Give the mooring ring a pale worn groove above its fixed waterline and keep the towpath continuous past the cabin. Ground any supporting figures or parked equipment at their actual contact points. Keep additional activity within the original closed loop.

## Fixed camera and composition

Make a compact Dutch-style bascule bridge over a narrow canal. Show a cyclist waiting at the barrier and a bridge keeper on the stationary bank. Look down the canal from a raised front corner so the lifting deck, overhead balance frame and coping stones all read against the water.

Use a 28° elevated orthographic view. Leave space above the raised deck and keep both banks and the visible gap under the bridge in frame. Give the terrain or street slice a readable cut edge. Preserve a narrow border outside the populated site. Compose for 16:9 and preserve the full shot when the window is resized.

Span a roughly 6 m canal between brick abutments. Carry a towpath along one bank behind coping stones and park the waiting bicycle behind the near barrier. Put the keeper and a small control pedestal on the fixed side. Include the recessed seat under the free end of the leaf and leave a real pocket behind the towers for the descending counterweight.

Keep parallel edges parallel. Fit the orthographic vertical span from the projected bounds of the complete slice at the specified elevation. Save the resulting span, target and camera quaternion as the reset pose. Compose the full 16:9 picture first. On a narrow screen reserve the missing aspect space outside the populated 16:9 composition. Keep the same sightline, contact points and cut edges visible.

Fit the populated footprint close to the opening frame, roughly 82–90% of its limiting dimension at 16:9, with a narrow border outside the set. Hold the prescribed camera angle and the subject’s apparent size. Bring adjacent scenery inward, step down tall foreground props, or place the next bay through a real opening if all the stock initially forces a wider lens. Reserve clear space for the specified action, sightline and paths. Group the perimeter stock at multiple heights. Shape the ground in steps and connect the foreground to its wider setting with the named path, structure or terrain. Let distant forms overlap while keeping a gap behind the main moving silhouette. Use daylight and smaller object scale to keep the far layer subordinate. Use instanced meshes and varied profiles for repeated stock while preserving the six distinct groups.

## Geometry, supports and surroundings

Model the deck as a timber leaf rotating on two coaxial bearings. Link it to an overhead rocker with two pin-ended side rods, using a parallelogram linkage that preserves rod length. Give the counterweighted tail real thickness and leave an open pocket over the abutment for its travel.

Use shared pivot positions to build both side linkages. Reflect the moving deck against the same continuous water geometry that receives the sky reflection. Keep all visible liquid in one fixed, connected mesh or volume. Put surface effects on that object and keep its boundary sealed against the enclosing geometry, with zero visible gaps at the edges or across the water itself.

Use bearing centres as construction points for the deck, rocker and four pin lugs. Give each side rod an eye around its moving pin. Duplicate the linkage across the bridge width with a shared angle. Timber planks should cross the bridge transversely and terminate against a steel nosing at the free tip.

## Materials and surface detail

Wear the white frame paint on joint edges, leave axle ends smoother and put moss only in sheltered mortar joints low on the quay. As the leaf lifts, expose darker planks underneath with bolt tails corresponding to the fasteners visible from above.

Keep separate the colour transmitted through the water, what the surface reflects and the light that is blocked by nearby scenery. Use a fixed coordinate frame for the large-scale water shape. Estimate local depth from the actual submerged support geometry. Increase absorption with path length, blend reflections with the viewing angle and keep the reflected horizon consistent with the main shot. Check a shallow or obstructed patch alongside open water to verify that the surface still meets objects through full wave displacement and that a reflection can be interrupted by real geometry. For the air-to-water interface, an index near 1.33 gives roughly 2% reflection head-on and a much stronger sky reflection near grazing incidence. Let this angle response and local depth determine the final balance.

## Water and its boundaries

Keep both banks on the same connected body of canal water. Carry it behind the coping, beneath the fixed deck pocket and under the whole lifting span. Do not split it at the bridge centreline. As the timber leaf rises, the exposed water must already have matching depth, normals and reflections. Mask the continuous surface with the actual banks and supports. Check the far corner of the abutment at the lowest camera incidence.

## Daylight and reflections

Set the light to a clear afternoon with a long reflection of the white-painted frame. Make the canal a single fixed, connected surface passing under the bearings and overlapping both banks. Generate ripples and masonry reflections in the water shader and dampen their amplitude close to the edges.

Choose a sunny bank and a cooler shaded bank. Mirror both and the white overhead frame into the canal, including objects outside the current image. Reduce short-wave amplitude at the coping without trimming the water coverage. Keep bridge shadows attached to the water under the leaf.

Work in linear light. Give the sun a finite angular size and use the stated openings, roof or outdoor sky to shape the daylight. Where direct sun is specified, let shadow edges sharpen near their caster and widen with distance. Use restrained contact darkening only at real joins. Match the generated outside world in reflections to the direction and colour of the actual daylight. Lock exposure and white balance for the full loop and orbit, then tone-map once for display.

## Motion, contacts and timing

Over 20 seconds raise the deck to a modest angle, pause and lower it onto its bearing pads. Keep both barriers down. Rotate the rocker in concert with the leaf and derive the side-rod orientations from their moving pins. Allow no walking or cycling onto the span.

Over 20 s ease to a roughly 30° opening, hold with the rods taut and return onto both pads. In the side elevation use equal opposing pivot-to-pivot distances for the parallelogram so struts have constant length at every angle. Solve the counterweight position from the rocker. Give the end of the free leaf a shallow landing recess outside its arc.

Use four side-elevation points from one local construction sketch as the master for both sides. The second side should be a translation across the deck width, which eliminates unintended torsion as the two pads meet.

Build a little working skeleton before dressing the joints. Give every pin a centre, an axis and a parent transform in model units. Evaluate the driving coordinate first, then the dependent links, then hands, sleeves and flexible covers. Use one consistent solution branch at a reversal. Compare fixed lengths at both limits and at two intermediate angles. A link can be the right length in the end poses and still cut through its frame halfway. Size the collision envelope to include the head of a pin, a turned cuff and the thickness of each moving plate.

Use a single deterministic elapsed-time source. Evaluate the action with u = (elapsed modulo 20) / 20. Bind transforms, deformation, material phase and event timing to that value. Evaluate each pose directly or replay a precomputed periodic solution. Pausing or throttling the tab must not introduce integration drift. At the wrap, match both pose and velocity, including child transforms and shader normals. An endpoint reached at nonzero speed continues into the next frame without an extra hold.

## Three frames to design around

- 0 s — show the free deck end seated on both abutment pads and the barriers down.
- 10 s — the raised deck reveals a continuous canal and a clear space beside its descending counterweight.
- 20 s — the deck has seated level again and the rods remain aligned with both rows of eyes.

## Camera, cinematic mode and controls

Show the two banks simultaneously in the default shot. On the reverse orbit expose the counterweight pocket and the bright diagonal of the reflected near rod. As the bridge opens, leave a window of canal visible between raised deck and fixed abutment.

Start playback immediately in the saved fixed view. Hold the camera perfectly still until a deliberate camera input. **C / Cinematic** starts a slow 360° orbit around the entire miniature, taking exactly 40 seconds, or two 20-second action loops. Use a stable up vector and a camera phase independent of the wrapped action phase. Keep the complete moving envelope in frame. Start the orbit from the current view with smooth easing, and restore the exact saved composition when Cinematic is switched off.

A deliberate drag or scroll enters manual inspection. Orbit about the same subject and clamp zoom before the near plane cuts the foreground. Return to a steady view on release. **Space** pauses or resumes scene and cinematic time together. **R / Reset View** restores time zero, the opening lens, the saved pose and fixed-camera playback. Place the orbit outside the full terrain footprint, with a small elevation change if a foreground structure would otherwise hide the subject for an entire quadrant. Keep physical occlusion for ordinary passes behind posts or scenery. Anchor the horizon to the world.

Put small **CINEMATIC** and **RESET VIEW** controls in the lower right, with keyboard equivalents and a discreet “Click for sound” hint. Fade the controls after about ten seconds of inactivity and wake them on pointer movement or keyboard focus. Keep the title in the browser tab and the picture clear of captions. Let only actual buttons consume pointer events.

## Original sound

Use gentle plucked notes, a small drive hum localised at the fixed bearing and water against masonry. Trigger one quiet double contact only as the two bearing pads seat. Fade the motor during the raised dwell and leave the cyclist and keeper at their stations.

Generate the score, ambience and effects with Web Audio oscillators, filtered seeded noise and shaped gain envelopes. Start or resume the AudioContext on the first click or tap and join the current scene phase. Place local action cues at the part making the sound and use the rendered camera orientation for stereo position. Fit the complete musical phrase into the 20 s action loop using whole bars. Repeat that score twice during each cinematic circuit. Crossfade noise beds at their boundary. Pause or reset the audio transport with the scene, allow a short gain ramp to prevent clicks, and do not create a second set of voices after a reset. Log sound activation and timestamped action cues once per actual event, never once per animation frame.

## Rendered checks

**Opening-frame check.** At thumbnail size read a white lift span between keeper's cabin and gabled house. At normal size trace from bicycle to barrier and from the gauge down to water. Look through the small downstream arch to confirm that the canal belongs to a continuous place.

Capture the fixed opening frame with the interface faded, before using zoom or Cinematic. At a 480 × 270 thumbnail, identify the subject and the two supporting shapes named in the check above. At 1280 × 720 verify that at least three specified objects from each of the first five groups can be picked out in that same shot. During the orbit, check all five items in each of the six groups, their contact with the set, and their clearance from the animated subject. If an area reads as bare flooring, a blank wall or a closed box when its furnishings should be visible, re-stage the pieces, open the shelving or improve the daylight, then render and inspect the fixed shot again.

The deck should meet both pads together as it closes, with no sudden camera or exposure change. Its reflected underside should gradually shorten as it lowers, and the canal must remain continuous in the space revealed beneath it.

At peak height look along a side rod and verify both eyes enclose their pins. At closure, inspect both pads from across the canal, then trace the visible surface beneath the leaf from bank to bank. The counterweight, rods, deck tip and gate must all have separate swept envelopes.

You must test the actual rendered HTML in **local headed Chromium**, using browser MCP or Playwright with a visible browser. Open the file directly from disk. Disable network access before reload and watch for page errors, missing resources, shader compile failures and WebGL errors. Wait for a painted frame. Inspect the composition at 1280 × 720 and at a portrait size such as 390 × 844. Verify the original shot stays still while the subject moves, all important shapes fit, and a foreground control never obscures the action after fading.

Inspect the three reference states above and watch a complete 20 s action cycle. Compare fixed-camera renders at 0 and 20 s under identical conditions, then inspect one frame on either side of the seam to catch a repeated frame, velocity jump or flickering surface. A paused test clock may expose exact times to the browser tools. Run **Cinematic** for its full 40 s circuit, inspect the back quarter and check that it passes the starting azimuth once. Exercise pause/resume, a manual inspection, Cinematic exit and Reset View. After the first click, check event logs against the visible actions and make sure a second click does not start a duplicate soundtrack. Correct visible failures and repeat the affected check. Claim only checks actually observed.

## Single-file HTML delivery

Draw everything in code, including reflections, environment, textures, markings, geometry, light and sound. You may use any rendering library or native browser graphics API, with the complete runtime, shaders, styles and dependencies embedded in the delivered HTML. Generate all visual and audio assets at runtime from code. Exclude CDNs, URL imports, network fetches, downloaded fonts and prebuilt images, HDRIs, models or recordings, including base64 copies. Keep procedurally generated detail repeatable with a fixed seed. Render at antialiased display resolution with a full-window canvas. Keep materials continuous on resize and exclude pixelation, dithering filters, watermarks and postprocessing that obscures the miniature.

Deliver only the complete, offline HTML source beginning with `<!doctype html>` and ending with `</html>`, with zero startup console errors.