# Newsstand

Create one complete, self-contained HTML file rendering **Newsstand** as a photorealistic, real-time 3D miniature in daylight. Open on the fixed composition described below. Build the entire scene in code. Use the suggested dimensions as modelling targets and keep proportions, material scale and clearances consistent from every angle.

## Furnish the scene

Give the kiosk a whole street corner. The rotating postcard rack stands between the dense newspaper wall and a second business visible down the pavement. Goods spill onto two organised levels of the stall, preserving a clear route round the rotating pockets.

Build all six groups below as part of the miniature. In the fixed opening shot, show the first five in overlapping foreground, middle-distance and background layers. Give each a recognisable silhouette. Use the last group to furnish the reverse side seen during the orbit. Place the dominant subject and the largest piece in each group before adding material effects. Have every group in place on the first fully rendered frame. Keep the named fittings, stock and loose objects physically present when seen from the side. If the build budget gets tight, simplify repeated meshes and instance stock while retaining the different silhouettes and occupied surfaces.

- **Pavement corner.** Place a folding placard for the morning edition, a rolled bundle of papers with a delivery band, a toe rail at the counter, a cast pavement cover, and a wire shopping basket on a shelf. Park the bundle at the delivery side, beyond the maximum radius of the postcards. Let the newspaper ends and the band show in sunlight.

- **Counter stock.** Include a wooden gum-box display, a jar of pencils, a stack of pocket maps, a tilting till with a small receipt roll, and a shallow saucer of change. Leave a clear handover strip along the lip. Put a small colour flag on the pocket-map cover so the product is recognisable without readable fine print.

- **Magazine wall.** Model three stepped magazine ledges, a rail of folded evening editions, a vertical comic-book pocket, a stack of local event guides, and a shelf clock with a round face. Vary the magazine trim heights and overlap issues as on a real display. Form the paper spines and corners in relief at the ledges.

- **Seller's stock side.** Build a sliding pigeonhole unit, a canvas delivery satchel, a roll of till paper, a twine spindle with a cutter guard, and a short folding stool. Leave one pigeonhole open with back issues visible. Tuck the stool under the shelf and hang the satchel out of the rack's swept circle.

- **Adjacent street.** Show a café window with a projecting sill, a café chair under a folded table, a street-name tile, a bicycle chained to a rail, and a curbside tree in a metal grate. Step the café wall back slightly to reveal its door recess. Model the tree trunk and use a modest canopy so the kiosk sign and rack remain clear.

- **Rear shutter return.** Include twin upper shutter guides, a folded weather awning, a parcel shelf with two addressed bundles, a shallow recycling box, and a downpipe bent around the sill. Group the bundles in real paper ends and tie loops. The side orbit should expose shutter depth and the mechanical connection of the awning brackets.

**Evidence of use.** Place a stationary café customer just inside the neighbouring doorway holding a folded edition of the paper displayed at the kiosk. Match its red masthead to one clipped front page. Keep the seller and red lighthouse postcard clear of the reader's silhouette throughout the orbit. Ground any supporting figures or parked equipment at their actual contact points. Keep additional activity within the original closed loop.

## Fixed camera and composition

Build a small street newsstand with its shutters folded back and a revolving postcard rack at the open corner. Look through the gap between the rack and the counter toward the seller. Hang folded newspapers from clips inside the kiosk and set a short stack on a shallow ledge outside.

Use a 27° elevated orthographic view from the pavement corner. Keep the revolving rack in front of the kiosk's dark entrance and the seller visible to one side. Give the terrain or street slice a readable cut edge. Preserve a narrow border outside the populated site. Compose for 16:9 and preserve the full shot when the window is resized.

Build a kiosk roughly 2.5 m across with the seller inside and a postcard rack at the outer corner. Leave an aisle between the rack and the pavement edge. Stack morning papers within the seller's reach, hang folded editions under the awning and show where the shutters park when open. Keep the rack shaft silhouetted against the entrance.

Keep parallel edges parallel. Fit the orthographic vertical span from the projected bounds of the complete slice at the specified elevation. Save the resulting span, target and camera quaternion as the reset pose. Compose the full 16:9 picture first. On a narrow screen reserve the missing aspect space outside the populated 16:9 composition. Keep the same sightline, contact points and cut edges visible.

Fit the populated footprint close to the opening frame, roughly 82–90% of its limiting dimension at 16:9, with a narrow border outside the set. Hold the prescribed camera angle and the subject’s apparent size. Bring adjacent scenery inward, step down tall foreground props, or place the next bay through a real opening if all the stock initially forces a wider lens. Reserve clear space for the specified action, sightline and paths. Group the perimeter stock at multiple heights. Give storage racks side panels, intermediate shelves and occupied lower levels. Keep daylight strong enough to distinguish their contents. Use instanced meshes and varied profiles for repeated stock while preserving the six distinct groups.

## Geometry, supports and surroundings

Generate half a dozen postcard illustrations in code from simple coastal landmarks. Give them plausible white borders and a slight bow inside the wire pockets. Build the rack from bent rods attached to a central shaft with a foot bearing. Use spare linework for newspaper columns and one or two genuinely legible headlines.

Generate the postcard art once into a texture atlas with padded cell borders. Give print and varnish independent material response to preserve the image through each highlight.

Bend each pocket from rods with a backstop, side wings and a bottom lip. Seat cards with a slight bow behind that lip and leave their white borders visible. Draw six different little coastal views procedurally, including a red lighthouse with an unmistakable roof against open sky. Make the rack shaft turn in a fixed foot bearing.

## Materials and surface detail

Put a gloss layer on postcard varnish above the printed image and a broader matte response on newsprint. Age the kiosk paint at the closed-shutter latch and the rack at the grab points. Set two short original newspaper headlines using system letters or generated paths large enough to read in close view.

Create all printed markings on a local procedural surface, at enough resolution for the nearest allowed camera distance. Keep ink, paper grain and the surrounding material in separate channels. Use mipmaps or analytic filtering to preserve line weights at steep viewing angles. Offset raised edges and thickness physically so the sheet or printed face can cast a narrow contact shadow. Where an object sits over a marking, let actual visibility and shadow govern the result. Inspect the stationary ink while moving the camera to catch texture swimming or raster crawl. Give the printed content a border of its own paper colour in the texture atlas and generate mip levels to protect that border. Use separate edge geometry only where its thickness affects silhouette or shadow.

## Daylight and reflections

Light the stand from the side with clear afternoon sun. Give the slatted shutter a broken shadow across the counter and the postcard varnish a modest, view-dependent gleam. Make the shaded paper stacks readable in neutral reflected daylight from the street.

Choose an afternoon sun that throws several shutter slat shadows across the counter. A narrow strip of street sky should catch cards as they face the open pavement and move away as the rack turns. Keep the seller's shaded face visible past the wirework.

Work in linear light. Give the sun a finite angular size and use the stated openings, roof or outdoor sky to shape the daylight. Where direct sun is specified, let shadow edges sharpen near their caster and widen with distance. Use restrained contact darkening only at real joins. Match the generated outside world in reflections to the direction and colour of the actual daylight. Lock exposure and white balance for the full loop and orbit, then tone-map once for display.

## Motion, contacts and timing

Over 12 seconds rotate the postcard rack through one complete turn, with a brief dwell each time a different face reaches the pavement. Use smooth acceleration between dwells. The base and kiosk stay fixed. Leave hand and sleeve clearance for the seller leaning on the counter.

Index a complete turn over 12 s. Choose the face count from the actual pocket arrangement, divide the cycle into that many equal segments and smoothly step one face pitch per segment with a short dwell. Parent rods, cards and mast to the rotating assembly. The fixed bearing, seller, ledge and shutters remain outside the maximum radius.

Add atlas padding filled with each card's edge colour at all available mip levels. Inspect the white border during the most oblique part of the turn for leaked colour from the neighbouring coastal illustration.

Establish a true spindle before adding anything visually eccentric. Build the visible rim in the plane perpendicular to its axis and assign shaft, paint marks, attached features and their shadows to the rotating part. Bearings and surrounding housings stay in the fixed frame. Evaluate angle from integrated travel or a closed phase and carry its derivative into the sound. For a rotating pattern that approaches the pixel spacing, filter the pattern's contrast in screen space. A sharp stationary bracket beside the turning feature gives the eye a stable reference at both wide and close views.

Use a single deterministic elapsed-time source. Evaluate the action with u = (elapsed modulo 12) / 12. Bind transforms, deformation, material phase and event timing to that value. Evaluate each pose directly or replay a precomputed periodic solution. Pausing or throttling the tab must not introduce integration drift. At the wrap, match both pose and velocity, including child transforms and shader normals. An endpoint reached at nonzero speed continues into the next frame without an extra hold.

## Three frames to design around

- 0 s — the red lighthouse card faces the street and the rack is settled at a detent.
- One indexed step later — another face dwells, with the lighthouse visible only as a receding edge.
- 12 s — the lighthouse is square to the street in the original pocket again.

## Camera, cinematic mode and controls

The rear orbit quarter should show the mast passing into its fixed bearing and the card backs against bent wire. In the opening view arrange the red lighthouse to disappear naturally around the rack and emerge again through silhouette and depth.

Start playback immediately in the saved fixed view. Hold the camera perfectly still until a deliberate camera input. **C / Cinematic** starts a slow 360° orbit around the entire miniature, taking exactly 24 seconds, or two 12-second action loops. Use a stable up vector and a camera phase independent of the wrapped action phase. Keep the complete moving envelope in frame. Start the orbit from the current view with smooth easing, and restore the exact saved composition when Cinematic is switched off.

A deliberate drag or scroll enters manual inspection. Orbit about the same subject and clamp zoom before the near plane cuts the foreground. Return to a steady view on release. **Space** pauses or resumes scene and cinematic time together. **R / Reset View** restores time zero, the opening lens, the saved pose and fixed-camera playback. Place the orbit outside the full terrain footprint, with a small elevation change if a foreground structure would otherwise hide the subject for an entire quadrant. Keep physical occlusion for ordinary passes behind posts or scenery. Anchor the horizon to the world.

Put small **CINEMATIC** and **RESET VIEW** controls in the lower right, with keyboard equivalents and a discreet “Click for sound” hint. Fade the controls after about ten seconds of inactivity and wake them on pointer movement or keyboard focus. Keep the title in the browser tab and the picture clear of captions. Let only actual buttons consume pointer events.

## Original sound

Write a light original street-side motif, a faint diffuse city wash and one quiet bearing detent at each indexed dwell. Keep the newspaper stacks and seller motionless. Set the rack click at a lower level when the camera is behind the kiosk wall.

Generate the score, ambience and effects with Web Audio oscillators, filtered seeded noise and shaped gain envelopes. Start or resume the AudioContext on the first click or tap and join the current scene phase. Place local action cues at the part making the sound and use the rendered camera orientation for stereo position. Fit the complete musical phrase into the 12 s action loop using whole bars. Repeat that score twice during each cinematic circuit. Crossfade noise beds at their boundary. Pause or reset the audio transport with the scene, allow a short gain ramp to prevent clicks, and do not create a second set of voices after a reset. Log sound activation and timestamped action cues once per actual event, never once per animation frame.

## Rendered checks

**Opening-frame check.** In the opening shot recognise the print wall, spinning postcards and café window in one glance. At normal size see the red lighthouse card pass in front of several different media types. The wire basket must clear the pavement sign, bundles and counter throughout its turn.

Capture the fixed opening frame with the interface faded, before using zoom or Cinematic. At a 480 × 270 thumbnail, identify the subject and the two supporting shapes named in the check above. At 1280 × 720 verify that at least three specified objects from each of the first five groups can be picked out in that same shot. During the orbit, check all five items in each of the six groups, their contact with the set, and their clearance from the animated subject. If an area reads as bare flooring, a blank wall or a closed box when its furnishings should be visible, re-stage the pieces, open the shelving or improve the daylight, then render and inspect the fixed shot again.

A particular red lighthouse postcard should disappear behind the rack, return facing the viewer, and carry its printed image with it. Its highlight must change as it turns. The projecting wire baskets should never strike the ledge or the open shutter.

Choose the lighthouse and follow its white border through a full turn. Check that the artwork remains centred in that card, varnish highlights respond independently and wire stops hold its corners. At the widest reach inspect clearance to the shutter edge, counter ledge and seller's sleeve.

You must test the actual rendered HTML in **local headed Chromium**, using browser MCP or Playwright with a visible browser. Open the file directly from disk. Disable network access before reload and watch for page errors, missing resources, shader compile failures and WebGL errors. Wait for a painted frame. Inspect the composition at 1280 × 720 and at a portrait size such as 390 × 844. Verify the original shot stays still while the subject moves, all important shapes fit, and a foreground control never obscures the action after fading.

Inspect the three reference states above and watch a complete 12 s action cycle. Compare fixed-camera renders at 0 and 12 s under identical conditions, then inspect one frame on either side of the seam to catch a repeated frame, velocity jump or flickering surface. A paused test clock may expose exact times to the browser tools. Run **Cinematic** for its full 24 s circuit, inspect the back quarter and check that it passes the starting azimuth once. Exercise pause/resume, a manual inspection, Cinematic exit and Reset View. After the first click, check event logs against the visible actions and make sure a second click does not start a duplicate soundtrack. Correct visible failures and repeat the affected check. Claim only checks actually observed.

## Single-file HTML delivery

Draw everything in code, including reflections, environment, textures, markings, geometry, light and sound. You may use any rendering library or native browser graphics API, with the complete runtime, shaders, styles and dependencies embedded in the delivered HTML. Generate all visual and audio assets at runtime from code. Exclude CDNs, URL imports, network fetches, downloaded fonts and prebuilt images, HDRIs, models or recordings, including base64 copies. Keep procedurally generated detail repeatable with a fixed seed. Render at antialiased display resolution with a full-window canvas. Keep materials continuous on resize and exclude pixelation, dithering filters, watermarks and postprocessing that obscures the miniature.

Deliver only the complete, offline HTML source beginning with `<!doctype html>` and ending with `</html>`, with zero startup console errors.
