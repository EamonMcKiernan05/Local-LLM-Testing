# Science Lab

Create one complete, self-contained HTML file rendering **Science Lab** as a photorealistic, real-time 3D miniature in daylight. Open on the fixed composition described below. Build the entire scene in code. Use the suggested dimensions as modelling targets and keep proportions, material scale and clearances consistent from every angle.

## Furnish the scene

Give the polariscope a fully equipped daylight materials lab. Stage a tall specimen cabinet to the left, the optical bench in the middle and a coupon-preparation counter to the right. Used brackets, cut blanks and archived examples should explain what the scientist is measuring.

Build all six groups below as part of the miniature. In the fixed opening shot, show the first five in overlapping foreground, middle-distance and background layers. Give each a recognisable silhouette. Use the last group to furnish the reverse side seen during the orbit. Place the dominant subject and the largest piece in each group before adding material effects. Have every group in place on the first fully rendered frame. Keep the named fittings, stock and loose objects physically present when seen from the side. If the build budget gets tight, simplify repeated meshes and instance stock while retaining the different silhouettes and occupied surfaces.

- **Near sample cart.** Place a shallow trolley with a ridged mat, a tray of clear drilled coupons, a caliper in a fitted recess, a folded lint-free cloth, and a rack of numbered sample tags. Place one curved coupon edge-on to show its thickness. Keep the front of the analyser open and let the tags repeat on the nearby specimen drawers.

- **Optical bench margin.** Include a spare linear polariser in a labelled slide mount, a black alignment target with a pinhole, a flip-up optical stop, a pair of cork-lined prism blocks, and a small knurled lens-cell spanner. Store these beside the active apparatus. The spare polariser stands in a holder outside the test light path, and the flip-up stop stays parked.

- **Preparation counter.** Model a guarded lever press for holding coupons, a small padded vice, a rack of graduated drill blanks, a tray of deburred plastic rings, and a set of radius templates on a peg. Put a partly trimmed blank in the vice and the finished rings in their tray. Nothing on this station moves while the scientist turns the analyser.

- **Specimen archive.** Build a glazed cabinet of stressed acrylic samples, a bank of flat card-index drawers, a felt-lined shelf of clear cutaways, a binder of plotted test curves, and a numbered peg strip. Show a mixture of flat, curved and bored samples in separate shallow slots. Stored samples appear clear in room daylight, with colour confined to the operating polariscope.

- **Room threshold.** Show a sealed inner window onto a small instrument store, a narrow worktop beyond it, a boxed portable microscope, an adjustable stool, and a shelf of opaque transit cases. Give the inner window a dark gasket and a real view into the inventory beyond. Leave the original north light as the main illumination.

- **Utility return.** Include a cable tray above the bench, a desktop power supply with a fixed display, a clamped cable drop, a vent grille with an angled hood, and a wall rack of sample carriers. Connect the supply to the rear of the light panel through clips. Let the orbit show the native grey and clear colours of the equipment from off-axis.

**Evidence of use.** Give one batch of drilled coupons a blue edge stripe that appears on an archive card and on an off-axis spare bracket. Seat a second researcher at the side counter in a stationary note-taking pose, with the main scientist’s hand kept clear against the analyser ring. The blue marking is ordinary ink. Ground any supporting figures or parked equipment at their actual contact points. Keep additional activity within the original closed loop.

## Fixed camera and composition

Build a daylight materials lab around a tabletop polariscope. Through the open corner, see a scientist watching a clear plastic bracket mounted between two upright optical frames. The observer's line of sight and the camera's sightline both pass through the overlapping apertures. Set a drawer cabinet and spare specimens along the rear wall.

Use a long-lens shot 22° above the bench. Tilt the optical assembly back until its axis points close to the camera and its aperture appears nearly circular. Frame the cutaway as one complete miniature. Give exposed floors and walls thickness. Keep the narrow surround outside the built scene. Compose for 16:9 and preserve the full shot when the window is resized.

Lay out the tabletop optical path from back to front as a neutral light panel, fixed linear polariser, stressed clear bracket, rotating analyser and observer. Leave a piece of the bracket projecting beyond the circular apertures. Put a spare clear specimen on the bench and three sample blocks in the rear cabinet. Leave a clean sightline for both scientist and camera.

Use a long-lens perspective with roughly 20–27° vertical field of view. Move the camera back until the entire miniature fits. Keep the specified downward viewing angle independent of the lens angle. Compose the full 16:9 picture first. On a narrow screen reserve the missing aspect space outside the populated 16:9 composition. Keep the same sightline, contact points and cut edges visible.

Fit the populated footprint close to the opening frame, roughly 82–90% of its limiting dimension at 16:9, with a narrow border outside the set. Hold the prescribed camera angle and the subject’s apparent size. Bring adjacent scenery inward, step down tall foreground props, or place the next bay through a real opening if all the stock initially forces a wider lens. Reserve clear space for the specified action, sightline and paths. Group the perimeter stock at multiple heights. Give storage racks side panels, intermediate shelves and occupied lower levels. Keep daylight strong enough to distinguish their contents. Use instanced meshes and varied profiles for repeated stock while preserving the six distinct groups.

## Geometry, supports and surroundings

Build the bracket as a bevelled extrusion with a round hole, two clamp pads and real thickness. Put the analyser in a knurled rotating ring. Bind an interference-colour shader to the bracket's local coordinates. Concentrate curved bands around the loaded hole and fade them toward the free ends. Mask the effect to the overlapping polariser apertures.

Calculate the relative analyser-to-stress angle per fragment and use wavelength-dependent retardance inside the specimen mask. Keep bench reflections and surface highlights in a separate lighting term.

Build the test bracket from an extruded outline with a bored hole, distinct front and back bevels and two contact pads loading the sides. Draw a smooth local field of principal stress direction and retardance around the hole. Mount the analyser in a knurled ring with an index notch and a stationary scale outside it.

## Materials and surface detail

Let the bracket's ordinary acrylic reflection and cut-edge absorption affect the whole part. Apply the interference colours only along rays that pass through both polarising elements and the loaded sample. Use the same local stress coordinates for both faces so the bands remain anchored around the hole as the ring turns.

Resolve nearby optical layers in physical order along the ray. Record a front hit and an exit distance where thickness matters. Use the distances inside each medium for absorption and the surface orientation for reflection or transmission. Resolve foreground opaque pieces before compositing background layers. Give edges and seals real cross-sections. From the reverse side of the orbit, inspect a grazing boundary and a face-on one in the same paused frame. Keeping the front reflection independent of the contents makes the transition through a curved housing much more convincing. Keep distinct face IDs or entry/exit intervals for the transparent layers. A backface needed for transmission should not also create a second opaque silhouette or apply absorption twice.

## Daylight and reflections

Use diffuse noon sky through a high north-facing window and a softly glowing neutral test panel behind the apparatus. Let daylight describe the room, glass edges and scientist's sleeve. Confine the bright interference colours to the optical path. Keep the benchtop satin grey so it catches soft reflections.

Let the high window supply the principal room daylight and put a broad highlight on the stationary bracket. The neutral panel supplies the transmitted test light. Keep its brightness below white clipping to retain differences between adjacent bands. The spare off-axis specimen receives only normal room lighting.

Work in linear light. Give the sun a finite angular size and use the stated openings, roof or outdoor sky to shape the daylight. Where direct sun is specified, let shadow edges sharpen near their caster and widen with distance. Use restrained contact darkening only at real joins. Match the generated outside world in reflections to the direction and colour of the actual daylight. Lock exposure and white balance for the full loop and orbit, then tone-map once for display.

## Motion, contacts and timing

Turn the analyser through a small arc and back in 12 seconds, moving the scientist's fingertips with the rim. Compute band intensity from the analyser angle and local stress direction. A spare piece of unstressed plastic on the bench stays clear throughout.

Turn the analyser a few degrees to either side over 12 s. For each of several visible wavelengths, pass a linear polarisation state through the local retarder, project it onto the analyser axis and square the amplitude magnitude. Combine wavelength intensities in linear colour. Drive the ring, index notch, fingertip and optical calculation from exactly the same angle.

Treat the two polariser frames as real apertures in three dimensions. For oblique rays evaluate where each intersects both circular openings. A screen-space circle centred on the bracket will fail this test during the orbit.

Establish a basis in each optical plane. Rotate the analyser axis within its plane and transform that axis into the same basis as the local stress field before projecting the transmitted state. Bound interference by the actual thickness and screen coverage of the specimen. Keep the ordinary dielectric highlight as a separate surface response. At an oblique angle the visible overlap can split or become narrow, so calculate it from eye rays and the two physical frame transforms.

Use a single deterministic elapsed-time source. Evaluate the action with u = (elapsed modulo 12) / 12. Bind transforms, deformation, material phase and event timing to that value. Evaluate each pose directly or replay a precomputed periodic solution. Pausing or throttling the tab must not introduce integration drift. At the wrap, match both pose and velocity, including child transforms and shader normals. An endpoint reached at nonzero speed continues into the next frame without an extra hold.

## Three frames to design around

- 0 s — establish a reference fringe pattern, an ordinary exterior bracket edge and a clear spare sample.
- At the positive and negative angle limits — the index notch moves and the bands alter in intensity around the same hole.
- 12 s — restore the original notch and optical pattern with no colour creeping outside the overlap.

## Camera, cinematic mode and controls

During the oblique portion of the orbit let the aperture overlap shrink naturally in projection. From behind the apparatus reveal both upright frame supports and clamp pads. Reserve the strongest fringe display for actual through-views where all optical components line up.

Start playback immediately in the saved fixed view. Hold the camera perfectly still until a deliberate camera input. **C / Cinematic** starts a slow 360° orbit around the entire miniature, taking exactly 24 seconds, or two 12-second action loops. Use a stable up vector and a camera phase independent of the wrapped action phase. Keep the complete moving envelope in frame. Start the orbit from the current view with smooth easing, and restore the exact saved composition when Cinematic is switched off.

A deliberate drag or scroll enters manual inspection. Orbit about the same subject and clamp zoom before the near plane cuts the foreground. Return to a steady view on release. **Space** pauses or resumes scene and cinematic time together. **R / Reset View** restores time zero, the opening lens, the saved pose and fixed-camera playback. Treat a wall that obscures the back view as a removable cutaway. Fade the obstructing panel while keeping its daylight occlusion stable. Retain the subject geometry, supporting props and their shadows through the fade.

Put small **CINEMATIC** and **RESET VIEW** controls in the lower right, with keyboard equivalents and a discreet “Click for sound” hint. Fade the controls after about ten seconds of inactivity and wake them on pointer movement or keyboard focus. Keep the title in the browser tab and the picture clear of captions. Let only actual buttons consume pointer events.

## Original sound

Use quiet sustained tones and unobtrusive lab ventilation. Add fine friction noise from the rotating ring under the scientist's fingertips. Keep the optical band animation acoustically silent. The idle spare specimen and drawer unit supply no extra cues.

Generate the score, ambience and effects with Web Audio oscillators, filtered seeded noise and shaped gain envelopes. Start or resume the AudioContext on the first click or tap and join the current scene phase. Place local action cues at the part making the sound and use the rendered camera orientation for stereo position. Fit the complete musical phrase into the 12 s action loop using whole bars. Repeat that score twice during each cinematic circuit. Crossfade noise beds at their boundary. Pause or reset the audio transport with the scene, allow a short gain ramp to prevent clicks, and do not create a second set of voices after a reset. Log sound activation and timestamped action cues once per actual event, never once per animation frame.

## Rendered checks

**Opening-frame check.** At thumbnail size recognise the circular optical rig, tall archive and lever press. At full size trace the material from a blank in the vice to a drilled sample in a labelled slot. Only the active bracket inside the overlapping apertures may show moving interference colours.

Capture the fixed opening frame with the interface faded, before using zoom or Cinematic. At a 480 × 270 thumbnail, identify the subject and the two supporting shapes named in the check above. At 1280 × 720 verify that at least three specified objects from each of the first five groups can be picked out in that same shot. During the orbit, check all five items in each of the six groups, their contact with the set, and their clearance from the animated subject. If an area reads as bare flooring, a blank wall or a closed box when its furnishings should be visible, re-stage the pieces, open the shelving or improve the daylight, then render and inspect the fixed shot again.

The free edge of the bracket outside the viewing ring should remain ordinary plastic. Inside the aperture, the bands should dim and brighten in place while a reflection of the real window stays fixed on the stationary specimen.

Pause at each analyser extreme to compare a coloured band against the hole rim and a fixed white window glint. The band intensity changes while both reference locations hold. Orbit until the apertures cease to overlap and check that free plastic looks ordinary. The spare sample must remain clear from all sides.

You must test the actual rendered HTML in **local headed Chromium**, using browser MCP or Playwright with a visible browser. Open the file directly from disk. Disable network access before reload and watch for page errors, missing resources, shader compile failures and WebGL errors. Wait for a painted frame. Inspect the composition at 1280 × 720 and at a portrait size such as 390 × 844. Verify the original shot stays still while the subject moves, all important shapes fit, and a foreground control never obscures the action after fading.

Inspect the three reference states above and watch a complete 12 s action cycle. Compare fixed-camera renders at 0 and 12 s under identical conditions, then inspect one frame on either side of the seam to catch a repeated frame, velocity jump or flickering surface. A paused test clock may expose exact times to the browser tools. Run **Cinematic** for its full 24 s circuit, inspect the back quarter and check that it passes the starting azimuth once. Exercise pause/resume, a manual inspection, Cinematic exit and Reset View. After the first click, check event logs against the visible actions and make sure a second click does not start a duplicate soundtrack. Correct visible failures and repeat the affected check. Claim only checks actually observed.

## Single-file HTML delivery

Draw everything in code, including reflections, environment, textures, markings, geometry, light and sound. You may use any rendering library or native browser graphics API, with the complete runtime, shaders, styles and dependencies embedded in the delivered HTML. Generate all visual and audio assets at runtime from code. Exclude CDNs, URL imports, network fetches, downloaded fonts and prebuilt images, HDRIs, models or recordings, including base64 copies. Keep procedurally generated detail repeatable with a fixed seed. Render at antialiased display resolution with a full-window canvas. Keep materials continuous on resize and exclude pixelation, dithering filters, watermarks and postprocessing that obscures the miniature.

Deliver only the complete, offline HTML source beginning with `<!doctype html>` and ending with `</html>`, with zero startup console errors.
