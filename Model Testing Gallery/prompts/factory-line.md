# Factory Line

Create one complete, self-contained HTML file rendering **Factory Line** as a photorealistic, real-time 3D miniature in daylight. Open on the fixed composition described below. Build the entire scene in code. Use the suggested dimensions as modelling targets and keep proportions, material scale and clearances consistent from every angle.

## Furnish the scene

Make the measuring head one station in an operating factory bay. A rack of unmachined castings and a partitioned dispatch cage bracket the stopped line. Add the services, storage and inspection paperwork needed to understand what happens immediately before and after the probe.

Build all six groups below as part of the miniature. In the fixed opening shot, show the first five in overlapping foreground, middle-distance and background layers. Give each a recognisable silhouette. Use the last group to furnish the reverse side seen during the orbit. Place the dominant subject and the largest piece in each group before adding material effects. Have every group in place on the first fully rendered frame. Keep the named fittings, stock and loose objects physically present when seen from the side. If the build budget gets tight, simplify repeated meshes and instance stock while retaining the different silhouettes and occupied surfaces.

- **Near-side tooling cart.** Place a slotted spanner rail, a collet tray, a roll of inspection tags, a folded blue shop cloth, and a deep scrap bin with curled metal turnings. Give the cart two shelf levels and lock its casters against the near bed leg. The turnings stay in the bin away from the three probe contacts.
- **Calibration bench.** Include a reference ring on a stand, a dial gauge with an articulated base, a small granite surface plate, a hinged gauge-block box, and a shaded bench light. Place the reference ring vertically to echo the pump bore. Keep the plate partly exposed so it looks like a surface for comparing parts.
- **Incoming parts rack.** Model a steel stillage of raw pump bodies, a timber dunnage divider, an empty pallet jack, a wire pouch of job cards, and a rubber-lined transfer shelf. Nest the raw castings in separate slots and keep the jack forks under the stillage. Give these unfinished shells wider highlights than the machined rims.
- **Process wall.** Build a distribution cabinet, a run of clipped air lines, a manifold with three gauges, a louvred extraction duct, and a clock above a shift board. Show branch lines turning down toward fixed machine-side sockets. Offset the clock from the measuring head to preserve the outline of the probes.
- **Despatch side.** Show a mesh-sided trolley cage, a stack of formed protective inserts, two lidded transit crates, a tape dispenser with a handle, and a shelf of folded inspection slips. Fit one housing-shaped cavity in the top insert. Turn the trolley sideways so the mesh and the packed layers behind it remain discernible.
- **Behind the guard.** Include a maintenance access door, a fixed isolation handle, an illuminated stack indicator, a cable ladder on standoffs, and a low bridge plate over the service trench. Connect the route from the operator aisle to the access door. Keep the original worker stationary and show the far legs of the conveyor beyond the trench.

**Evidence of use.** Set an inspector in a stationary seated pose at the calibration bench on the far side of the guard. Turn the body toward the dial gauge and put a completed inspection card beside the reference ring. Keep the original line operator and all three contact tips individually readable in the main shot. Ground any supporting figures or parked equipment at their actual contact points. Keep additional activity within the original closed loop.

## Fixed camera and composition

Frame a short factory inspection line from above its open side. Three unfinished aluminium pump housings sit on separate pallets. The middle one is beneath a blue measuring head. Place a worker beyond the guard and leave a clear foreground view under the line to the rollers, legs and cable trays.

Use an orthographic view about 29° above the lane. Stagger the three pallets in screen space so none of the bored openings overlaps the next. Frame the cutaway as one complete miniature. Give exposed floors and walls thickness. Keep the narrow surround outside the built scene. Compose for 16:9 and preserve the full shot when the window is resized.

Set three pallet stops along a roughly 3 m section of conveyor. Centre the middle casting under a blue crosshead. Use the gap below the bed to show roller axles, cable tray hangers and levelling feet touching the concrete. Behind the guard leave a standing aisle for the operator and a painted boundary that stops at the closed access panel.

Keep parallel edges parallel. Fit the orthographic vertical span from the projected bounds of the complete slice at the specified elevation. Save the resulting span, target and camera quaternion as the reset pose. Compose the full 16:9 picture first. On a narrow screen reserve the missing aspect space outside the populated 16:9 composition. Keep the same sightline, contact points and cut edges visible.

Fit the populated footprint close to the opening frame, roughly 82–90% of its limiting dimension at 16:9, with a narrow border outside the set. Hold the prescribed camera angle and the subject’s apparent size. Bring adjacent scenery inward, step down tall foreground props, or place the next bay through a real opening if all the stock initially forces a wider lens. Reserve clear space for the specified action, sightline and paths. Group the perimeter stock at multiple heights. Give storage racks side panels, intermediate shelves and occupied lower levels. Keep daylight strong enough to distinguish their contents. Use instanced meshes and varied profiles for repeated stock while preserving the six distinct groups.

## Geometry, supports and surroundings

Build each housing around a real through-bore, split flange, bolt ears and shallow casting ribs. Use one rough cast finish on the shell and tighter directional marks on the machined rim. Give the inspection head three short probe stems with ball tips. Model the clear guard as a framed panel whose reflections leave the measurement visible.

Build each flange as an annular mesh with inner walls and chamfers, and instance the recurring bolts. Lay machining marks concentrically around each bore.

Cut a through-bore in each casting deep enough for the far rim to appear inside it. Add a split flange and holes through the ears. Use locating dowels to register each housing to its own pallet. Build three coplanar target pads and use their coordinates to place the probe axes and ball tips.

## Materials and surface detail

Put concentric machining traces only on machined faces and coarser cast grain over the rest. Seat the flange bolt heads against real shoulders. Give the blue crosshead a powder coat with worn guide edges, and make the guard panel reflections weaker over the inspection gap.

Render paint as a dielectric layer over a substrate. In a chipped region, expose the substrate and change its roughness and reflection together. Give broad painted faces enough subtle curvature to bend the main opening's highlight. Add rolled or chamfered edges where the object is made from sheet or cast metal, choosing the radius from the section thickness. At the default zoom, keep the whole form, the working joint and variations in its finish legible at their respective scales. Fade finer damage before it resolves into scattered black or white pixels. As starting material targets, put intact enamel near perceptual roughness 0.25–0.45 and dusty exposed surfaces nearer 0.65. Keep intact opaque paint nonmetallic even when the support beneath is steel.

## Daylight and reflections

Bright early-afternoon daylight enters through sawtooth glazing. Repeat the roof-bar shadows along the concrete, interrupt them where the machine bed rises, and use pale floor bounce to reveal the housings' undersides. Keep the status lamps small against the daylight.

Break the sawtooth-window shadow at the machine bed and let a second part continue below it on the concrete. Through a bore the viewer should see the lit face of a far roller or the background guard. Preserve the thin white arc on the machined rim.

Work in linear light. Give the sun a finite angular size and use the stated openings, roof or outdoor sky to shape the daylight. Where direct sun is specified, let shadow edges sharpen near their caster and widen with distance. Use restrained contact darkening only at real joins. Match the generated outside world in reflections to the direction and colour of the actual daylight. Lock exposure and white balance for the full loop and orbit, then tone-map once for display.

## Motion, contacts and timing

Hold the pallets at the inspection stop. In an eight-second cycle lower the measuring head along its guide, slow for the last few millimetres, touch the three raised pads, pause and retract. The tips should meet the pads together. Attach the flexible service loop to its moving bracket at one end and its fixed tray at the other.

Move the head vertically over 8 s with a slow final approach. Compute the contact height for each ball centre as pad height plus ball radius, then align the fixture so all three contacts coincide. Stop there and hold before retracting. Let the service loop change curvature while both its clamps stay attached.

Place one fixed witness bolt on a pallet and one on the crosshead bracket. Test their camera parallax as the head descends to detect accidental movement of the guard, pallets or camera pivot.

Define the guide as a line in the stationary frame, with a physical upper and lower limit. Derive the moving assembly from one scalar coordinate along that line. Evaluate the grip, fittings, cable ends and cast shadows after applying that transform. Compute maximum travel using the nearest actual moving surface, then check the full swept volume against its surroundings. Use continuous position and speed through approach and departure and leave a few legible frames at a specified dwell. Inspect the back of the mechanism, where a bracket offset can reveal hidden drift.

Use a single deterministic elapsed-time source. Evaluate the action with u = (elapsed modulo 8) / 8. Bind transforms, deformation, material phase and event timing to that value. Evaluate each pose directly or replay a precomputed periodic solution. Pausing or throttling the tab must not introduce integration drift. At the wrap, match both pose and velocity, including child transforms and shader normals. An endpoint reached at nonzero speed continues into the next frame without an extra hold.

## Three frames to design around

- 0 s — the raised head leaves three distinct gaps above the pads.
- 4 s — hold with three ball tips just touching the three supports, cable slack moved to the lower bend.
- 8 s — the head retracts to its upper stop with the outer castings and pallets still registered.

## Camera, cinematic mode and controls

On the far orbit reveal the underside of the middle flange, the locating pins and the guard's standoff distance. From the operator side leave separation between the three stems in projection. The two parked outer pallets should provide stable reference points all the way around.

Start playback immediately in the saved fixed view. Hold the camera perfectly still until a deliberate camera input.

A deliberate drag or scroll enters manual inspection. Orbit about the same subject and clamp zoom before the near plane cuts the foreground. Return to a steady view on release. **R / Reset View** restores time zero, the opening lens, the saved pose and fixed-camera playback. Treat a wall that obscures the back view as a removable cutaway. Fade the obstructing panel while keeping its daylight occlusion stable. Retain the subject geometry, supporting props and their shadows through the fade.

Put small **RESET VIEW** button in the lower right

## Rendered checks

**Opening-frame check.** At opening size identify the incoming castings, blue measuring head and packed dispatch trolley. At full size follow the same bore shape from raw casting to reference ring to packing insert. The new equipment must leave daylight visible under each raised probe.

Capture the fixed opening frame with the interface faded, before using zoom or Cinematic. At a 480 × 270 thumbnail, identify the subject and the two supporting shapes named in the check above. At 1280 × 720 verify that at least three specified objects from each of the first five groups can be picked out in that same shot. During the orbit, check all five items in each of the six groups, their contact with the set, and their clearance from the animated subject. If an area reads as bare flooring, a blank wall or a closed box when its furnishings should be visible, re-stage the pieces, open the shelving or improve the daylight, then render and inspect the fixed shot again.

The sun should draw a thin bright ring along the machined rim without whitening the whole casting. Seen through the guard, all three tips, their contact points and the gap that opens on retraction must remain legible.

Freeze one frame before, during and after the contact dwell. Verify three visible air gaps close together, with neither ball submerged in a pad. Inspect the central bore from the opposite side and trace both service-loop ends. Watch the outer pallets while cycling to catch accidental shared transforms.

You must test the actual rendered HTML in **local headed Chromium**, using browser MCP or Playwright with a visible browser. Open the file directly from disk. Disable network access before reload and watch for page errors, missing resources, shader compile failures and WebGL errors. Wait for a painted frame. Inspect the composition at 1280 × 720 and at a portrait size such as 390 × 844. Verify the original shot stays still while the subject moves, all important shapes fit, and a foreground control never obscures the action after fading.

Inspect the three reference states above and watch a complete 8 s action cycle. Compare fixed-camera renders at 0 and 8 s under identical conditions, then inspect one frame on either side of the seam to catch a repeated frame, velocity jump or flickering surface. A paused test clock may expose exact times to the browser tools. Run **Cinematic** for its full 16 s circuit, inspect the back quarter and check that it passes the starting azimuth once. Exercise pause/resume, a manual inspection, Cinematic exit and Reset View. After the first click, check event logs against the visible actions and make sure a second click does not start a duplicate soundtrack. Correct visible failures and repeat the affected check. Claim only checks actually observed.

## Single-file HTML delivery

Draw everything in code, including reflections, environment, textures, markings, geometry, light and sound. You may use any rendering library or native browser graphics API, with the complete runtime, shaders, styles and dependencies embedded in the delivered HTML. Generate all visual and audio assets at runtime from code. Exclude CDNs, URL imports, network fetches, downloaded fonts and prebuilt images, HDRIs, models or recordings, including base64 copies. Keep procedurally generated detail repeatable with a fixed seed. Render at antialiased display resolution with a full-window canvas. Keep materials continuous on resize and exclude pixelation, dithering filters, watermarks and postprocessing that obscures the miniature.

Deliver only the complete, offline HTML source beginning with `<!doctype html>` and ending with `</html>`, with zero startup console errors.

DO NOT TOUCH OR LOOK AT ANY FILES OUTSIDE THIS WORKSPACE OR IN ANY OTHER DSH WORKSPACES. DO NOT READ OR COPY CODE FROM ANY OTHER WORKSPACES.