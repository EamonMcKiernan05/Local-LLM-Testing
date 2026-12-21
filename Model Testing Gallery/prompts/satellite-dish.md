# Satellite Dish

Create one complete, self-contained HTML file rendering **Satellite Dish** as a photorealistic, real-time 3D miniature in daylight. Open on the fixed composition described below. Build the entire scene in code. Use the suggested dimensions as modelling targets and keep proportions, material scale and clearances consistent from every angle.

## Furnish the scene

Build the dish into the roof of a working hill station, with a glazed control cabin on one flank, a cable service area on the other and an access road coming up the valley. Keep the dish's rim and support truss open against the distant sky.

Build all six groups below as part of the miniature. In the fixed opening shot, show the first five in overlapping foreground, middle-distance and background layers. Give each a recognisable silhouette. Use the last group to furnish the reverse side seen during the orbit. Place the dominant subject and the largest piece in each group before adding material effects. Have every group in place on the first fully rendered frame. Keep the named fittings, stock and loose objects physically present when seen from the side. If the build budget gets tight, simplify repeated meshes and instance stock while retaining the different silhouettes and occupied surfaces.

- **Near roof edge.** Place a parapet coping with an expansion joint, a gravel-retaining strip, a roof scupper with a protective grille, a short duct on rubber feet, and a walkway of raised paving slabs. Run the pavers between the cabin and pedestal. Keep the scupper and gravel inset at roof level so they convey scale without interrupting the truss.

- **Pedestal service position.** Include a fixed local-control console, a folded portable step, a clip board with a bearing sketch, a small rack of fixed spanner sizes, and a marked exclusion stripe around the drive base. Put the console outside the full counterweight swing. Set the tools on its fixed side so the technician has a plausible maintenance position.

- **Glazed control cabin.** Model a sloped equipment console, a wall of two instrument racks, an articulated desk light, a chair with a five-spoke base, and a louvred cabin door. Tilt the glazing slightly toward the valley and leave a darker backing so the equipment shows through. Keep the cabin below the dish rim.

- **Roof services.** Build three fixed cable trays on standoffs, a weatherproof junction cabinet, a bird-screened intake grille, a compact cooling unit with visible fins, and a conduit bridge over the walkway. Carry the rigid cable route to the fixed pedestal clip and then to the original flexible moving loop. Show supports casting shadows across the roof gravel.

- **Valley approach.** Show a winding access road, a lower switchback retaining wall, a distant service building, a line of utility poles with sagging wires, and two bands of low scrub on the ridge. Let the road appear, disappear behind terrain and reappear on the switchback. Give the far building a roof return and less contrast than the station.

- **Back of the roof.** Include a latched roof hatch with a curb, a fixed guard around the ladder opening, a rainwater downpipe, a rack of stored panel covers, and a capped spare feed assembly in a cradle. Seat the spare feed well away from the moving bowl. During the rear orbit show its similarity to the feed suspended at the dish focus.

**Evidence of use.** Place a stationary seated operator inside the control cabin facing a display with an original graph. Repeat the rooftop technician's blue workwear as a small secondary colour in the cabin. The same yellow cable marker can appear on the fixed control socket and on the diagram pinned to the local console. Ground any supporting figures or parked equipment at their actual contact points. Keep additional activity within the original closed loop.

## Fixed camera and composition

Build a flat-roofed tracking station overlooking a pale valley. A white parabolic dish fills the upper half of the miniature. Its drive pedestal sits over a service hatch and a technician in a blue jacket stands below the swept area for scale. Look across the open front parapet and leave sky visible through the support truss.

Use a 24° elevated long-lens view. Offset the pedestal against the roof hatch and give the top rim of the dish a clean outline against the pale valley sky. Give the terrain or street slice a readable cut edge. Preserve a narrow border outside the populated site. Compose for 16:9 and preserve the full shot when the window is resized.

Set a roughly 3 m dish on a flat service roof with a parapet low enough to see the ring bearing. Put the hatch and a fixed conduit away from the swept envelope. A technician stands beyond the counterweight path. Use two procedural valley ridges, one behind the other, so the station silhouette stays readable without an image backdrop.

Use a long-lens perspective with roughly 20–27° vertical field of view. Move the camera back until the entire miniature fits. Keep the specified downward viewing angle independent of the lens angle. Compose the full 16:9 picture first. On a narrow screen reserve the missing aspect space outside the populated 16:9 composition. Keep the same sightline, contact points and cut edges visible.

Fit the populated footprint close to the opening frame, roughly 82–90% of its limiting dimension at 16:9, with a narrow border outside the set. Hold the prescribed camera angle and the subject’s apparent size. Bring adjacent scenery inward, step down tall foreground props, or place the next bay through a real opening if all the stock initially forces a wider lens. Reserve clear space for the specified action, sightline and paths. Group the perimeter stock at multiple heights. Shape the ground in steps and connect the foreground to its wider setting with the named path, structure or terrain. Let distant forms overlap while keeping a gap behind the main moving silhouette. Use daylight and smaller object scale to keep the far layer subordinate. Use instanced meshes and varied profiles for repeated stock while preserving the six distinct groups.

## Geometry, supports and surroundings

Construct the reflector from radial gores sampled from a paraboloid. Give the panel joints small reveal gaps backed by ribs, and place the feed at the geometric focus on three struts. Model a ring bearing, elevation trunnions, rear counterweight and a cable loop clipped to the stationary pedestal at its base.

Compute the reflector from an explicit focal length and place the feed from that same parameter. The rear stiffeners must follow the bowl's curvature.

Choose a focal length around 1.1 m and generate the bowl as z = r²/(4f) in its local frame. Fit each gore between shared radial boundaries and back small seams with actual rib faces. Place the feed phase-centre marker at (0,0,f) in that same frame. Build short trunnions and a counterweight opposite the throat.

## Materials and surface detail

Use fine matt powder coat on the panels, slightly smoother fastener caps and less weathering on the protected rear truss. Place shallow gravel around the pedestal base and an unbroken roof seal at the cable duct. Frame the bowl's lip with a rim that reads as a real section in profile.

Render paint as a dielectric layer over a substrate. In a chipped region, expose the substrate and change its roughness and reflection together. Give broad painted faces enough subtle curvature to bend the main opening's highlight. Add rolled or chamfered edges where the object is made from sheet or cast metal, choosing the radius from the section thickness. At the default zoom, keep the whole form, the working joint and variations in its finish legible at their respective scales. Fade finer damage before it resolves into scattered black or white pixels. As starting material targets, put intact enamel near perceptual roughness 0.25–0.45 and dusty exposed surfaces nearer 0.65. Keep intact opaque paint nonmetallic even when the support beneath is steel.

## Daylight and reflections

Clear late-morning sun should draw the support shadows across the pale dish and illuminate one side of the roof gravel. Keep the dish's powder coat slightly rough and give the bare fasteners compact highlights. Use atmospheric falloff only on the distant valley ridges.

Choose a clear sun direction that makes the feed-strut shadows cross several gores. A panel seam can interrupt the highlight locally, but the underlying paraboloid should read as continuous. Apply atmospheric desaturation to the distant ridges while the dish and technician retain local contrast.

Work in linear light. Give the sun a finite angular size and use the stated openings, roof or outdoor sky to shape the daylight. Where direct sun is specified, let shadow edges sharpen near their caster and widen with distance. Use restrained contact darkening only at real joins. Match the generated outside world in reflections to the direction and colour of the actual daylight. Lock exposure and white balance for the full loop and orbit, then tone-map once for display.

## Motion, contacts and timing

In a 20-second calibration sweep, yaw the dish a few degrees either side of the valley and back while its elevation stays constant. Parent the feed and counterweight to the reflector, let the cable flex within its slack, and keep the roof fixtures outside the swept volume.

Use a smooth 20 s yaw through a small calibrated span, e.g. ±6°, with fixed elevation. Parent bowl, truss, struts and feed to the yaw assembly. Keep the pedestal and hatch stationary. Fit the cable return as a slack curve joining the fixed clip and rotating plug, checking its minimum clearance from the roof and ring.

For the side-view test, intersect several rays parallel to the optical axis with the analytic dish and reflect them using its normals. They should agree near the chosen focus. Keep this construction aid off the finished artwork.

Establish a true spindle before adding anything visually eccentric. Build the visible rim in the plane perpendicular to its axis and assign shaft, paint marks, attached features and their shadows to the rotating part. Bearings and surrounding housings stay in the fixed frame. Evaluate angle from integrated travel or a closed phase and carry its derivative into the sound. For a rotating pattern that approaches the pixel spacing, filter the pattern's contrast in screen space. A sharp stationary bracket beside the turning feature gives the eye a stable reference at both wide and close views.

Use a single deterministic elapsed-time source. Evaluate the action with u = (elapsed modulo 20) / 20. Bind transforms, deformation, material phase and event timing to that value. Evaluate each pose directly or replay a precomputed periodic solution. Pausing or throttling the tab must not introduce integration drift. At the wrap, match both pose and velocity, including child transforms and shader normals. An endpoint reached at nonzero speed continues into the next frame without an extra hold.

## Three frames to design around

- 0 s — point the bowl toward the valley centre with the technician clear of both arms.
- 5 and 15 s — compare the two yaw extremes, opposite changes in strut shadow and safe cable slack.
- 20 s — the centre heading, feed position relative to the dish and cable shape return.

## Camera, cinematic mode and controls

At the back of the orbit reveal the actual ribs under the shaped panels and the counterweight clearance to the hatch. Seen obliquely the feed may project to one side of the bowl centre. Preserve its three-dimensional focal position as the camera angle changes.

Start playback immediately in the saved fixed view. Hold the camera perfectly still until a deliberate camera input. **C / Cinematic** starts a slow 360° orbit around the entire miniature, taking exactly 40 seconds, or two 20-second action loops. Use a stable up vector and a camera phase independent of the wrapped action phase. Keep the complete moving envelope in frame. Start the orbit from the current view with smooth easing, and restore the exact saved composition when Cinematic is switched off.

A deliberate drag or scroll enters manual inspection. Orbit about the same subject and clamp zoom before the near plane cuts the foreground. Return to a steady view on release. **Space** pauses or resumes scene and cinematic time together. **R / Reset View** restores time zero, the opening lens, the saved pose and fixed-camera playback. Place the orbit outside the full terrain footprint, with a small elevation change if a foreground structure would otherwise hide the subject for an entire quadrant. Keep physical occlusion for ordinary passes behind posts or scenery. Anchor the horizon to the world.

Put small **CINEMATIC** and **RESET VIEW** controls in the lower right, with keyboard equivalents and a discreet “Click for sound” hint. Fade the controls after about ten seconds of inactivity and wake them on pointer movement or keyboard focus. Keep the title in the browser tab and the picture clear of captions. Let only actual buttons consume pointer events.

## Original sound

Use an airy original electronic phrase, gentle rooftop wind and a modest geared-drive tone that follows absolute yaw speed. Taper the tone at the endpoints. Keep the instrument silent electrically and avoid invented radio voices or transmission beeps.

Generate the score, ambience and effects with Web Audio oscillators, filtered seeded noise and shaped gain envelopes. Start or resume the AudioContext on the first click or tap and join the current scene phase. Place local action cues at the part making the sound and use the rendered camera orientation for stereo position. Fit the complete musical phrase into the 20 s action loop using whole bars. Repeat that score twice during each cinematic circuit. Crossfade noise beds at their boundary. Pause or reset the audio transport with the scene, allow a short gain ramp to prevent clicks, and do not create a second set of voices after a reset. Log sound activation and timestamped action cues once per actual event, never once per animation frame.

## Rendered checks

**Opening-frame check.** At reduced size read the bowl, glazed cabin and road switchback as distinct shapes. At full size trace power from the cabinet to the stationary clip and the flexing cable. In both yaw extremes every roof fixture should remain outside the swept counterweight.

Capture the fixed opening frame with the interface faded, before using zoom or Cinematic. At a 480 × 270 thumbnail, identify the subject and the two supporting shapes named in the check above. At 1280 × 720 verify that at least three specified objects from each of the first five groups can be picked out in that same shot. During the orbit, check all five items in each of the six groups, their contact with the set, and their clearance from the animated subject. If an area reads as bare flooring, a blank wall or a closed box when its furnishings should be visible, re-stage the pieces, open the shelving or improve the daylight, then render and inspect the fixed shot again.

The struts' shadow should move across the dish as its orientation changes. The visible annulus around the bearing should stay concentric, and the feed should remain centred over the same point in the reflector at every angle.

At the two yaw limits sight down the dish axis and inspect the feed, then move to the side and compare its offset from the vertex with f. Watch one strut shadow move relative to a seam and check the cable loop stays attached. The fixed parapet must never move with the bearing.

You must test the actual rendered HTML in **local headed Chromium**, using browser MCP or Playwright with a visible browser. Open the file directly from disk. Disable network access before reload and watch for page errors, missing resources, shader compile failures and WebGL errors. Wait for a painted frame. Inspect the composition at 1280 × 720 and at a portrait size such as 390 × 844. Verify the original shot stays still while the subject moves, all important shapes fit, and a foreground control never obscures the action after fading.

Inspect the three reference states above and watch a complete 20 s action cycle. Compare fixed-camera renders at 0 and 20 s under identical conditions, then inspect one frame on either side of the seam to catch a repeated frame, velocity jump or flickering surface. A paused test clock may expose exact times to the browser tools. Run **Cinematic** for its full 40 s circuit, inspect the back quarter and check that it passes the starting azimuth once. Exercise pause/resume, a manual inspection, Cinematic exit and Reset View. After the first click, check event logs against the visible actions and make sure a second click does not start a duplicate soundtrack. Correct visible failures and repeat the affected check. Claim only checks actually observed.

## Single-file HTML delivery

Draw everything in code, including reflections, environment, textures, markings, geometry, light and sound. You may use any rendering library or native browser graphics API, with the complete runtime, shaders, styles and dependencies embedded in the delivered HTML. Generate all visual and audio assets at runtime from code. Exclude CDNs, URL imports, network fetches, downloaded fonts and prebuilt images, HDRIs, models or recordings, including base64 copies. Keep procedurally generated detail repeatable with a fixed seed. Render at antialiased display resolution with a full-window canvas. Keep materials continuous on resize and exclude pixelation, dithering filters, watermarks and postprocessing that obscures the miniature.

Deliver only the complete, offline HTML source beginning with `<!doctype html>` and ending with `</html>`, with zero startup console errors.