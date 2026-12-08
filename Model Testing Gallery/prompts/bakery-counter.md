# Bakery Counter

Create one complete, self-contained HTML file rendering **Bakery Counter** as a photorealistic, real-time 3D miniature in daylight. Open on the fixed composition described below. Build the entire scene in code. Use the suggested dimensions as modelling targets and keep proportions, material scale and clearances consistent from every angle.

## Furnish the scene

Build a bakery in the middle of its morning trade. The tart case turns toward a tall cooling trolley, while a green bread slicer and a bank of pigeonholes balance the opposite side. Breads and packaging should make the room identifiable even behind the curved reflection.

Build all six groups below as part of the miniature. In the fixed opening shot, show the first five in overlapping foreground, middle-distance and background layers. Give each a recognisable silhouette. Use the last group to furnish the reverse side seen during the orbit. Place the dominant subject and the largest piece in each group before adding material effects. Have every group in place on the first fully rendered frame. Keep the named fittings, stock and loose objects physically present when seen from the side. If the build budget gets tight, simplify repeated meshes and instance stock while retaining the different silhouettes and occupied surfaces.

- **Customer corner.** Place a nested stack of wicker bread baskets, a low freestanding menu board, a ribbed coconut-fibre mat, a brass queue post with a strap, and a return tray for reusable coffee cups. Tuck the baskets under the front ledge. Leave a clear triangle of floor in front of the case so its curved toe and the baker's position read together.

- **Display around the tart row.** Include a narrow loaf of seeded rye on a cut board, a tray of flour-dusted rolls, three fruit buns with paper cases, a plate of spiral pastries, and little bent-wire price holders. Keep each product in its own bay at a different height. Preserve the working gap for the tart server and use the lowest goods beside the baker's hands.

- **Cooling and packing station.** Model a tall wheeled cooling trolley, a partly filled sheet of croissants, a wooden peel with flour on its blade, a roll of bakery tissue, and a dispenser of flat paper bags. Slide one dark baking sheet halfway onto its rails. Let the tips of two croissants catch sunlight and stack folded paper bags within reach of the service opening.

- **Bread-slicing wall.** Build a green hand-fed loaf slicer with a closed guard, a crumb drawer, a shelf of unsliced tin loaves, a row of paper sleeves, and a stack of striped bread cloths. Face the short end of the slicer toward the viewer. Show the crumb drawer slightly ajar and cloths draped over the shelf rail, outside the serving path.

- **Bake-room doorway.** Show a viewing window in the swinging door, a ribbed oven frontage beyond, a nest of perforated loaf tins, a flour bin on locking casters, and a ticket rail with clipped batch slips. Stage a thin second room visible through the doorway. Group the tins below the batch tickets so the oven and trolley feel connected to the day’s stock.

- **Staff side of the counter.** Include a narrow till drawer, a till-roll spindle, a hanging linen apron, a lidded compost pail, and a shelf of folded pastry cartons. Park the pail in a recessed foot bay. Open one carton to reveal its folded tabs and hang the apron where the rear orbit can see it clear of the baker.

**Evidence of use.** Give the packer a partly folded box bearing a small original wheat stamp. Put the same physical stamp beside the till and a closed box in the waiting hands of a stationary customer at the far counter end. Keep that customer's head and sleeves clear of the baker's hand and the pastry viewing band. Ground any supporting figures or parked equipment at their actual contact points. Keep additional activity within the original closed loop.

## Fixed camera and composition

Look into a neighbourhood bakery through an open service corner. A glass counter curves around a row of custard tarts. Behind it a baker reaches for the last empty place in a display row. Put the bread racks high on the far wall and leave enough floor visible to ground the case and the baker.

Use a 30° elevated long-lens view across the bend in the cabinet. Reserve a gap in the reflections at the height of the baker's hands. Frame the cutaway as one complete miniature. Give exposed floors and walls thickness. Keep the narrow surround outside the built scene. Compose for 16:9 and preserve the full shot when the window is resized.

Use the curve of a roughly 1.8 m service case to connect two short runs of tarts. Leave one server-width of working space behind the staff opening and a dark rectangle at apron height behind the moving hand. Put cooling trays on wall brackets, a paper sleeve dispenser near the till and a few crumbs inside the case where a customer could not brush them away.

Use a long-lens perspective with roughly 20–27° vertical field of view. Move the camera back until the entire miniature fits. Keep the specified downward viewing angle independent of the lens angle. Compose the full 16:9 picture first. On a narrow screen reserve the missing aspect space outside the populated 16:9 composition. Keep the same sightline, contact points and cut edges visible.

Fit the populated footprint close to the opening frame, roughly 82–90% of its limiting dimension at 16:9, with a narrow border outside the set. Hold the prescribed camera angle and the subject’s apparent size. Bring adjacent scenery inward, step down tall foreground props, or place the next bay through a real opening if all the stock initially forces a wider lens. Reserve clear space for the specified action, sightline and paths. Group the perimeter stock at multiple heights. Give storage racks side panels, intermediate shelves and occupied lower levels. Keep daylight strong enough to distinguish their contents. Use instanced meshes and varied profiles for repeated stock while preserving the six distinct groups.

## Geometry, supports and surroundings

Form tart shells with irregular fluted rims and layered pastry edges. Vary the baked speckles and browned custard tops with a fixed seed. Build the display glass with a continuous curved bend, a polished front lip and narrow supports. Give crumbs actual size variation and cluster them under the serving shelf.

Build the curved case from a continuous profile with consistent normals. Introduce roughness variations on the surface of the glass independently from the baked goods behind it.

Build a tart around a shallow dish profile and vary the flute count or rim damage slightly between individual shells. Depress the custard below the lip and pull its height up a little near the edges. Model the thin server blade, neck and handle as distinct connected shapes. Leave enough blade visible beneath the hero tart to explain its support.

## Materials and surface detail

Give custard an irregular toasted skin with a few dark blisters raised above a satin centre. The pastry fractures should run in layers round each curved flute. Let shelf brackets interrupt the white tile reflection in the curved glass. Put fingerprints near the service lip and keep the viewing band clean.

Make each visible pane a bounded optical surface with an identifiable edge and a physical seat. Resolve the opaque room first, then the transmitted scene and exterior reflection. Count glass thickness once at a shared boundary. Use view-angle reflectance, with modest face-on reflections and stronger ones near grazing angles. Keep opaque mullions and near objects in front of transmitted content. During the side orbit, fall back to an offscreen rendering of the procedural room or analytic scene intersection if a reflected object leaves the screen. Avoid black borders at the viewport edge. A useful starting glass index is about 1.5. Keep clean, face-on panes close to smooth and broaden only the dirty or deliberately frosted regions. Thickness belongs in the scene's length units.

## Daylight and reflections

Late-morning sun from the shopfront grazes the tarts from behind. Give the edible glaze a restrained highlight and let the pale tiled wall fill the shadowed crusts. Reflect the shopfront in the top bend of the case, leaving a clear band through which to see the food.

Arrange the shop window so a broad highlight rolls off the bend above the food. Let the tart rims cast tiny scallops toward the staff side. The cabinet shelf should bounce enough light into the dark underside of the blade to separate it from its shadow.

Work in linear light. Give the sun a finite angular size and use the stated openings, roof or outdoor sky to shape the daylight. Where direct sun is specified, let shadow edges sharpen near their caster and widen with distance. Use restrained contact darkening only at real joins. Match the generated outside world in reflections to the direction and colour of the actual daylight. Lock exposure and white balance for the full loop and orbit, then tone-map once for display.

## Motion, contacts and timing

Show the baker sliding one fluted tart on a flat server forward to check its position, then drawing it back over 10 seconds. Keep the tart and server rigidly together and the other tarts stationary. Guide the wrist along the open staff side of the case.

Keep the blade on a nearly level working plane. Use a 7–9 cm stroke with a short dwell at each end of the ten-second cycle. Parent the tart to the blade throughout. Lock the grip to the handle, solve the elbow on the staff side and move the wrist just enough to avoid passing through the curved lip.

Give the curved pane inner and outer profiles consistent thickness through the bend. Form analytic or sampled normals from that profile so the window reflection runs continuously across the top shoulder.

Set up a contact target on each interacting surface and a second reference point a short distance behind it, so both orientation and position can be recovered. Define clear approach, contact, hold and separation intervals in the loop. During contact, transfer motion to the supported object or compliant surface through that target. Keep a small visible gap where no pressure is applied. Use the same contact state to drive the shadow, deformation and any sound event. Check the full extremities of hands and held props on either side of the working position.

Use a single deterministic elapsed-time source. Evaluate the action with u = (elapsed modulo 10) / 10. Bind transforms, deformation, material phase and event timing to that value. Evaluate each pose directly or replay a precomputed periodic solution. Pausing or throttling the tab must not introduce integration drift. At the wrap, match both pose and velocity, including child transforms and shader normals. An endpoint reached at nonzero speed continues into the next frame without an extra hold.

## Three frames to design around

- 0 s — the tart sits on the server with its fluted shadow tucked beneath the shell.
- 5 s — hold at full extension with a thin rim of exposed blade and a gap to the next tart.
- 10 s — the server reaches its starting ledge and the nearest crumb is still in the same place.

## Camera, cinematic mode and controls

As the camera rounds the staff side, reveal the open access gap, the heel of the hand and the narrow ledge carrying the shelf. From the customer side retain a sightline under the blade without lowering the camera into the cabinet.

Start playback immediately in the saved fixed view. Hold the camera perfectly still until a deliberate camera input. **C / Cinematic** starts a slow 360° orbit around the entire miniature, taking exactly 20 seconds, or two 10-second action loops. Use a stable up vector and a camera phase independent of the wrapped action phase. Keep the complete moving envelope in frame. Start the orbit from the current view with smooth easing, and restore the exact saved composition when Cinematic is switched off.

A deliberate drag or scroll enters manual inspection. Orbit about the same subject and clamp zoom before the near plane cuts the foreground. Return to a steady view on release. **Space** pauses or resumes scene and cinematic time together. **R / Reset View** restores time zero, the opening lens, the saved pose and fixed-camera playback. Treat a wall that obscures the back view as a removable cutaway. Fade the obstructing panel while keeping its daylight occlusion stable. Retain the subject geometry, supporting props and their shadows through the fade.

Put small **CINEMATIC** and **RESET VIEW** controls in the lower right, with keyboard equivalents and a discreet “Click for sound” hint. Fade the controls after about ten seconds of inactivity and wake them on pointer movement or keyboard focus. Keep the title in the browser tab and the picture clear of captions. Let only actual buttons consume pointer events.

## Original sound

Use a gentle original brushed-and-plucked phrase over low bakery room tone. Synthesize a light steel-on-rail scrape only if the blade grazes the serving ledge. Otherwise use a sleeve rustle on the reach. Keep the nearby bread racks and parked pastries quiet.

Generate the score, ambience and effects with Web Audio oscillators, filtered seeded noise and shaped gain envelopes. Start or resume the AudioContext on the first click or tap and join the current scene phase. Place local action cues at the part making the sound and use the rendered camera orientation for stereo position. Fit the complete musical phrase into the 10 s action loop using whole bars. Repeat that score twice during each cinematic circuit. Crossfade noise beds at their boundary. Pause or reset the audio transport with the scene, allow a short gain ramp to prevent clicks, and do not create a second set of voices after a reset. Log sound activation and timestamped action cues once per actual event, never once per animation frame.

## Rendered checks

**Opening-frame check.** In the opening shot read the tall cooling trolley, low pastry case and green slicer as three separate shapes. At full size distinguish a loaf, a spiral pastry and a tart through the glass. Leave the server and its scalloped shadow clearly visible.

Capture the fixed opening frame with the interface faded, before using zoom or Cinematic. At a 480 × 270 thumbnail, identify the subject and the two supporting shapes named in the check above. At 1280 × 720 verify that at least three specified objects from each of the first five groups can be picked out in that same shot. During the orbit, check all five items in each of the six groups, their contact with the set, and their clearance from the animated subject. If an area reads as bare flooring, a blank wall or a closed box when its furnishings should be visible, re-stage the pieces, open the shelving or improve the daylight, then render and inspect the fixed shot again.

The pastry rim should cast a tiny scalloped shadow on the server. Leave enough room between the moving tart and its neighbour that their silhouettes remain distinct, and keep smudges fixed to the glass while the server passes behind it.

At maximum reach compare the tart-to-neighbour gap from above and through the curved front. At the two holds the scalloped shadow and the thin metal edge should stop together. Scrub back to frame zero and confirm that every seed speck, crust crack and fingerprint occupies its original surface location.

You must test the actual rendered HTML in **local headed Chromium**, using browser MCP or Playwright with a visible browser. Open the file directly from disk. Disable network access before reload and watch for page errors, missing resources, shader compile failures and WebGL errors. Wait for a painted frame. Inspect the composition at 1280 × 720 and at a portrait size such as 390 × 844. Verify the original shot stays still while the subject moves, all important shapes fit, and a foreground control never obscures the action after fading.

Inspect the three reference states above and watch a complete 10 s action cycle. Compare fixed-camera renders at 0 and 10 s under identical conditions, then inspect one frame on either side of the seam to catch a repeated frame, velocity jump or flickering surface. A paused test clock may expose exact times to the browser tools. Run **Cinematic** for its full 20 s circuit, inspect the back quarter and check that it passes the starting azimuth once. Exercise pause/resume, a manual inspection, Cinematic exit and Reset View. After the first click, check event logs against the visible actions and make sure a second click does not start a duplicate soundtrack. Correct visible failures and repeat the affected check. Claim only checks actually observed.

## Single-file HTML delivery

Draw everything in code, including reflections, environment, textures, markings, geometry, light and sound. You may use any rendering library or native browser graphics API, with the complete runtime, shaders, styles and dependencies embedded in the delivered HTML. Generate all visual and audio assets at runtime from code. Exclude CDNs, URL imports, network fetches, downloaded fonts and prebuilt images, HDRIs, models or recordings, including base64 copies. Keep procedurally generated detail repeatable with a fixed seed. Render at antialiased display resolution with a full-window canvas. Keep materials continuous on resize and exclude pixelation, dithering filters, watermarks and postprocessing that obscures the miniature.

Deliver only the complete, offline HTML source beginning with `<!doctype html>` and ending with `</html>`, with zero startup console errors.
