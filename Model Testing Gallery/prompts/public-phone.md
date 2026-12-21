# Public Phone

Create one complete, self-contained HTML file rendering **Public Phone** as a photorealistic, real-time 3D miniature in daylight. Open on the fixed composition described below. Build the entire scene in code. Use the suggested dimensions as modelling targets and keep proportions, material scale and clearances consistent from every angle.

## Furnish the scene

Make the red phone box a piece of a lived-in British high street. A stationer's window and the entrance to a little courtyard give it neighbours. Keep the telephone door's moving grid clear against a light strip of pavement, with the box itself the strongest colour.

Build all six groups below as part of the miniature. In the fixed opening shot, show the first five in overlapping foreground, middle-distance and background layers. Give each a recognisable silhouette. Use the last group to furnish the reverse side seen during the orbit. Place the dominant subject and the largest piece in each group before adding material effects. Have every group in place on the first fully rendered frame. Keep the named fittings, stock and loose objects physically present when seen from the side. If the build budget gets tight, simplify repeated meshes and instance stock while retaining the different silhouettes and occupied surfaces.

- **Near kerb.** Place a granite kerbstone with a chipped corner, a narrow road gully, a row of pale crossing studs, a cast utility cover, and a shopping bag with two folded handles. Tuck the shopping bag beyond the maximum swing. Align the kerb joints, gutter and studs so the street surface has a readable direction.

- **Inside the kiosk.** Include a recessed coin return, a narrow directory shelf, a chained directory in a protective cover, a small instruction card behind glass, and a writing ledge worn along its front edge. Keep the handset visible in its cradle above these items. Hang the directory short of the door closer and its moving shadows.

- **Stationer's display.** Model a bow-front shop window, a rotating pen stand parked on the sill, a stepped row of notebooks, a hanging paper-roll blind, and a recessed entrance mat. Give the notebooks solid spines and vary their heights. Put the shop wall beside the kiosk so its warm interior is visible through a side pane on the orbit.

- **Courtyard mouth.** Build a low wrought gate, a brick gate pier with a stone cap, a bicycle leaning in a wall rack, a bin-store door in the return, and a climbing plant on fixed wires. Keep the gate latched and the climber on the masonry. The courtyard's small depth should reveal another surface through the ironwork.

- **Far side of the street.** Show a ground-floor bay with lace curtains, a slate shop sign on brackets, a chimney stack with two pots, a short terrace roofline, and a small tree in a square tree pit. Model these features as shapes that are both seen along the street and reflected at grazing angles in the kiosk. Keep their colours quieter than the red enamel.

- **Behind the kiosk.** Include a bolted service plate, a small cast pavement box, a wall-mounted letter slot, a cast-iron downpipe with a shoe, and a hinged cellar grate flush with the paving. Run a narrow strip of stone between the kiosk and shop wall. Let the orbit expose the wall fixtures and the junction between the grate and the building.

**Evidence of use.** Let the same blue-topped notebook appear in the stationer's window and peek from the folded paper bag outside the box. Add one worn semicircle where the directory cover rests on the interior shelf. The relationship between shopping street and telephone should be visible in the objects without another actor. Ground any supporting figures or parked equipment at their actual contact points. Keep additional activity within the original closed loop.

## Fixed camera and composition

Build a single red public telephone box on a sunny street corner. Look through its partly open door toward a black handset on its cradle. Build the kerb, folded shopping bag, stationer's frontage and courtyard mouth described above. Run a continuous pavement through all three parts of the block so the door and grid shadows have a clear place to land.

Use a 26° elevated orthographic view looking toward the hinge side. Keep the door's outer edge against a pale section of street so the arc stays readable. Give the terrain or street slice a readable cut edge. Preserve a narrow border outside the populated site. Compose for 16:9 and preserve the full shot when the window is resized.

Set the telephone box back from the kerb on a paved corner. Leave a clear wedge of paving beyond its ajar door so the shadow has somewhere to fall. Place the folded bag beyond maximum swing and leave space inside for the handset shelf. Give the street a narrow gutter and a contrasting joint across the intended path of the door shadow.

Keep parallel edges parallel. Fit the orthographic vertical span from the projected bounds of the complete slice at the specified elevation. Save the resulting span, target and camera quaternion as the reset pose. Compose the full 16:9 picture first. On a narrow screen reserve the missing aspect space outside the populated 16:9 composition. Keep the same sightline, contact points and cut edges visible.

Fit the populated footprint close to the opening frame, roughly 82–90% of its limiting dimension at 16:9, with a narrow border outside the set. Hold the prescribed camera angle and the subject’s apparent size. Bring adjacent scenery inward, step down tall foreground props, or place the next bay through a real opening if all the stock initially forces a wider lens. Reserve clear space for the specified action, sightline and paths. Group the perimeter stock at multiple heights. Give storage racks side panels, intermediate shelves and occupied lower levels. Keep daylight strong enough to distinguish their contents. Use instanced meshes and varied profiles for repeated stock while preserving the six distinct groups.

## Geometry, supports and surroundings

Model the cast frame with recessed panel faces, glazing beads, separate upper sign panels and a rounded roof that sheds rain. Give the door real thickness and a top-mounted closer. Draw the dial or keypad procedurally and hang a helical handset cord with both ends attached.

Build the hinges as pins through fixed brackets. Cast fine frame shadows from geometry and filter the window transmission independently of the opaque grid.

Fit the painted door within a deep rebate and hinge it about true fixed pins outside the leaf thickness. Make the closer as two constant-length links with pivots on leaf and jamb. Form the cord from a helical sweep with short strain reliefs at both ends. Support the handset in two solid cradle forks.

## Materials and surface detail

Run narrow chips down the lower kick area of the old red enamel and leave the top arch cleaner. Thicken glazing beads on surviving original panes, add one slightly milkier pane and keep the black handset satin. Give the pavement joints a separate rough mineral finish.

Make each visible pane a bounded optical surface with an identifiable edge and a physical seat. Resolve the opaque room first, then the transmitted scene and exterior reflection. Count glass thickness once at a shared boundary. Use view-angle reflectance, with modest face-on reflections and stronger ones near grazing angles. Keep opaque mullions and near objects in front of transmitted content. During the side orbit, fall back to an offscreen rendering of the procedural room or analytic scene intersection if a reflected object leaves the screen. Avoid black borders at the viewport edge. A useful starting glass index is about 1.5. Keep clean, face-on panes close to smooth and broaden only the dirty or deliberately frosted regions. Thickness belongs in the scene's length units.

## Daylight and reflections

Use clear midafternoon sun across the street. Let the panes cast their mullion grid onto the paving, with weaker glass transmission where an old pane is slightly milky. A broad sky reflection should run along the surviving enamel, breaking around chips that expose dark iron.

Set the afternoon sun obliquely enough for the door grid and the fixed back grid to cast distinct patterns. Glass transmits a softer patch between the opaque bars. Let a blue-white reflection stay attached to the curvature of the roof as the near grid moves.

Work in linear light. Give the sun a finite angular size and use the stated openings, roof or outdoor sky to shape the daylight. Where direct sun is specified, let shadow edges sharpen near their caster and widen with distance. Use restrained contact darkening only at real joins. Match the generated outside world in reflections to the direction and colour of the actual daylight. Lock exposure and white balance for the full loop and orbit, then tone-map once for display.

## Motion, contacts and timing

Over 12 seconds a steady breeze pushes the already ajar door a few degrees wider, then the closer draws it back to the original angle. Use one hinge axis and compute the two closer-arm angles from their fixed mounts. Keep the shopping bag beyond the entire swing.

Make the door oscillate gently from an initial opening of roughly 20° to a few degrees wider during 12 s. Let the closer's return differ subtly in timing from the gust-driven opening. Derive its elbow from the intersection of two circles centred on the moving and fixed pins, retaining the same solution branch. Keep hinge, handset and cord mounts fixed.

Give the fixed frame and moving door distinct shadow casters. At shallow sun angles use a tight light-space range around this street slice so the two superimposed grids hold their separate edges on the paving.

Build a little working skeleton before dressing the joints. Give every pin a centre, an axis and a parent transform in model units. Evaluate the driving coordinate first, then the dependent links, then hands, sleeves and flexible covers. Use one consistent solution branch at a reversal. Compare fixed lengths at both limits and at two intermediate angles. A link can be the right length in the end poses and still cut through its frame halfway. Size the collision envelope to include the head of a pin, a turned cuff and the thickness of each moving plate.

Use a single deterministic elapsed-time source. Evaluate the action with u = (elapsed modulo 12) / 12. Bind transforms, deformation, material phase and event timing to that value. Evaluate each pose directly or replay a precomputed periodic solution. Pausing or throttling the tab must not introduce integration drift. At the wrap, match both pose and velocity, including child transforms and shader normals. An endpoint reached at nonzero speed continues into the next frame without an extra hold.

## Three frames to design around

- 0 s — the door starts ajar, casting a second mullion grid beside the fixed frame shadow.
- 6 s — it reaches its widest pose with the closer's elbow outside the header and the bag untouched.
- 12 s — the spring restores its original angle without latching.

## Camera, cinematic mode and controls

At the kerb-side part of the orbit show the full outer edge and the handle silhouetted against pale street. On the opposite side rise enough to see the closer's arm configuration. Keep the folded shopping bag distinct from the moving door corner.

Start playback immediately in the saved fixed view. Hold the camera perfectly still until a deliberate camera input. **C / Cinematic** starts a slow 360° orbit around the entire miniature, taking exactly 24 seconds, or two 12-second action loops. Use a stable up vector and a camera phase independent of the wrapped action phase. Keep the complete moving envelope in frame. Start the orbit from the current view with smooth easing, and restore the exact saved composition when Cinematic is switched off.

A deliberate drag or scroll enters manual inspection. Orbit about the same subject and clamp zoom before the near plane cuts the foreground. Return to a steady view on release. **Space** pauses or resumes scene and cinematic time together. **R / Reset View** restores time zero, the opening lens, the saved pose and fixed-camera playback. Place the orbit outside the full terrain footprint, with a small elevation change if a foreground structure would otherwise hide the subject for an entire quadrant. Keep physical occlusion for ordinary passes behind posts or scenery. Anchor the horizon to the world.

Put small **CINEMATIC** and **RESET VIEW** controls in the lower right, with keyboard equivalents and a discreet “Click for sound” hint. Fade the controls after about ten seconds of inactivity and wake them on pointer movement or keyboard focus. Keep the title in the browser tab and the picture clear of captions. Let only actual buttons consume pointer events.

## Original sound

Use sparse mellow music with light street air, a quiet hinge rub during opening and a closer hiss on return. The door is ajar at both endpoints, so it never slams or latches. Leave the phone on the cradle without a ringer sound.

Generate the score, ambience and effects with Web Audio oscillators, filtered seeded noise and shaped gain envelopes. Start or resume the AudioContext on the first click or tap and join the current scene phase. Place local action cues at the part making the sound and use the rendered camera orientation for stereo position. Fit the complete musical phrase into the 12 s action loop using whole bars. Repeat that score twice during each cinematic circuit. Crossfade noise beds at their boundary. Pause or reset the audio transport with the scene, allow a short gain ramp to prevent clicks, and do not create a second set of voices after a reset. Log sound activation and timestamped action cues once per actual event, never once per animation frame.

## Rendered checks

**Opening-frame check.** At thumbnail size identify the phone box, bow window and courtyard gate. At full size distinguish the directory from the loose shopping bag. The fixed paving joint across which the grid shadow travels must remain visible for the entire sweep.

Capture the fixed opening frame with the interface faded, before using zoom or Cinematic. At a 480 × 270 thumbnail, identify the subject and the two supporting shapes named in the check above. At 1280 × 720 verify that at least three specified objects from each of the first five groups can be picked out in that same shot. During the orbit, check all five items in each of the six groups, their contact with the set, and their clearance from the animated subject. If an area reads as bare flooring, a blank wall or a closed box when its furnishings should be visible, re-stage the pieces, open the shelving or improve the daylight, then render and inspect the fixed shot again.

Watch the door-grid shadow pivot over a straight pavement joint. The booth's fixed grid shadow should stay put. The handset and cord must remain inside the booth, clear of both the moving door and the path of the closer.

Pause at widest opening and trace the closer through both links and three pivots. At both extremes inspect the front edge relative to the folded bag and the cord inside. Use the same straight pavement joint to compare where the moving grid crosses it and where the fixed grid stays.

You must test the actual rendered HTML in **local headed Chromium**, using browser MCP or Playwright with a visible browser. Open the file directly from disk. Disable network access before reload and watch for page errors, missing resources, shader compile failures and WebGL errors. Wait for a painted frame. Inspect the composition at 1280 × 720 and at a portrait size such as 390 × 844. Verify the original shot stays still while the subject moves, all important shapes fit, and a foreground control never obscures the action after fading.

Inspect the three reference states above and watch a complete 12 s action cycle. Compare fixed-camera renders at 0 and 12 s under identical conditions, then inspect one frame on either side of the seam to catch a repeated frame, velocity jump or flickering surface. A paused test clock may expose exact times to the browser tools. Run **Cinematic** for its full 24 s circuit, inspect the back quarter and check that it passes the starting azimuth once. Exercise pause/resume, a manual inspection, Cinematic exit and Reset View. After the first click, check event logs against the visible actions and make sure a second click does not start a duplicate soundtrack. Correct visible failures and repeat the affected check. Claim only checks actually observed.

## Single-file HTML delivery

Draw everything in code, including reflections, environment, textures, markings, geometry, light and sound. You may use any rendering library or native browser graphics API, with the complete runtime, shaders, styles and dependencies embedded in the delivered HTML. Generate all visual and audio assets at runtime from code. Exclude CDNs, URL imports, network fetches, downloaded fonts and prebuilt images, HDRIs, models or recordings, including base64 copies. Keep procedurally generated detail repeatable with a fixed seed. Render at antialiased display resolution with a full-window canvas. Keep materials continuous on resize and exclude pixelation, dithering filters, watermarks and postprocessing that obscures the miniature.

Deliver only the complete, offline HTML source beginning with `<!doctype html>` and ending with `</html>`, with zero startup console errors.