# Stained Glass Studio

Create one complete, self-contained HTML file rendering **Stained Glass Studio** as a photorealistic, real-time 3D miniature in daylight. Open on the fixed composition described below. Build the entire scene in code. Use the suggested dimensions as modelling targets and keep proportions, material scale and clearances consistent from every angle.

## Furnish the scene

Arrange glass storage, the cutting station and the leading-up bench around the pivoting panel. A vertical rack of coloured sheets and a wall of full-scale cartoons frame the conservator. Keep the drawing surface receiving the red projection pale and open.

Build all six groups below as part of the miniature. In the fixed opening shot, show the first five in overlapping foreground, middle-distance and background layers. Give each a recognisable silhouette. Use the last group to furnish the reverse side seen during the orbit. Place the dominant subject and the largest piece in each group before adding material effects. Have every group in place on the first fully rendered frame. Keep the named fittings, stock and loose objects physically present when seen from the side. If the build budget gets tight, simplify repeated meshes and instance stock while retaining the different silhouettes and occupied surfaces.

- **Near edge of the bench.** Place a shallow crate of coloured offcuts, a grozing-pliers rack, a lead came knife in its block, a small square of cork under a glass chip, and a stiff bench brush. Separate the glass by colour and expose cut edges at the rim of the crate. Keep this equipment at the near corner outside the whole projected patch.

- **Leading-up shelf.** Include a spool of solder, a block with a parked soldering iron, a bundle of straight H-section cames, a row of horseshoe nails in a divided tray, and a board holding a half-built practice panel. Show the open H-shaped end of a came beside the practice piece. Keep the soldering station idle during the conservator's tilt.

- **Sheet-glass rack.** Model a timber A-frame sheet rack, an amber textured sheet, a deep blue streaked sheet, a pale green sheet with a cut corner, and a pair of leather carrying straps. Leave narrow air gaps between sheets so their colours and thickness separate at the outer ends. Angle the rack away from the direct sun path onto the hero drawing.

- **Cartoon and pattern wall.** Build a full-size floral cartoon on a pin board, a suspended bundle of rolled drawings, a set of numbered card templates, a light table with a closed hinged lid, and a clip rail with trial rubbings. Repeat the red leaf's outline in one card template. Pin one rubbing slightly proud of the wall so it casts a real shadow.

- **Courtyard beyond the window.** Show a brick sill with a stone cap, a small work trestle outside, an empty timber delivery A-frame, a strip of courtyard paving, and a climbing vine on a wire frame. Direct daylight through the actual window and keep the vine to one reveal. The courtyard should read through a clear portion of glazing without competing with the projected coloured patch.

- **Cabinet behind the easel.** Include a rack of edge clamps, a drawer of soldered sample joints, a wall-hung apron with split pockets, a lidded scrap-glass bin, and a low rest for finished panels. Park a small dry finished panel on the rest outside the sun beam. Let the rear orbit expose the easel feet and the clearance between storage and tilting frame.

**Evidence of use.** Fit the red leaf's cut profile to one missing shape in a larger red offcut on the bench. Place a card template in the gap with a pin register at its stem. From across the room the same distinctive leaf should be findable in three forms before the easel starts moving. Ground any supporting figures or parked equipment at their actual contact points. Keep additional activity within the original closed loop.

## Fixed camera and composition

Show a conservator comparing a loose stained-glass panel with a full-size paper drawing on a studio bench. Aim across the bench toward a deep, south-facing window. Put the panel in a pivoting easel just inside the window, with the drawing near enough for a coloured projection to reach it.

Use a long-lens view 32° above the bench. Leave room between the easel's bottom rail and the projected outline so both versions of the pattern are readable. Frame the cutaway as one complete miniature. Give exposed floors and walls thickness. Keep the narrow surround outside the built scene. Compose for 16:9 and preserve the full shot when the window is resized.

Place an easel on a deep bench close to its south-facing window. The drawing lies horizontally just beyond the panel's lower edge along the real sun path. Weight its corners outside the coloured projection. Put a few labelled glass samples against the rear sill and keep one large red leaf distinct in both the source pattern and the drawing.

Use a long-lens perspective with roughly 20–27° vertical field of view. Move the camera back until the entire miniature fits. Keep the specified downward viewing angle independent of the lens angle. Compose the full 16:9 picture first. On a narrow screen reserve the missing aspect space outside the populated 16:9 composition. Keep the same sightline, contact points and cut edges visible.

Fit the populated footprint close to the opening frame, roughly 82–90% of its limiting dimension at 16:9, with a narrow border outside the set. Hold the prescribed camera angle and the subject’s apparent size. Bring adjacent scenery inward, step down tall foreground props, or place the next bay through a real opening if all the stock initially forces a wider lens. Reserve clear space for the specified action, sightline and paths. Group the perimeter stock at multiple heights. Give storage racks side panels, intermediate shelves and occupied lower levels. Keep daylight strong enough to distinguish their contents. Use instanced meshes and varied profiles for repeated stock while preserving the six distinct groups.

## Geometry, supports and surroundings

Generate an irregular leaf-and-stem pattern as fitted glass pieces within raised lead cames. Give each piece a tinted body and low-amplitude wavy normals. Build solder beads at intersections, two edge clamps and plywood feet on the easel. Draw matching lead lines on the paper in its own texture coordinates.

Generate the panel mesh and the tint projection from the same region map. Let solder and lead block the direct sun while diffuse sky still illuminates the paper behind them.

Generate the leaf boundaries once as adjoining closed polygons. Offset each interior to leave space for a continuous network of H-section lead cames. Form rounded solder beads where branches meet and clamp the finished panel at two real edges. Draw the matching pattern at full scale on the paper before fixing it to the bench.

## Materials and surface detail

Give each coloured piece a slight thickness-dependent tint and a low, smooth distortion field. Make the lead opaque and softly reflective, the solder brighter at a few joints and the graphite drawing matte. Keep the strongest detailed ripples away from tiny pieces where they would glitter.

Make each visible pane a bounded optical surface with an identifiable edge and a physical seat. Resolve the opaque room first, then the transmitted scene and exterior reflection. Count glass thickness once at a shared boundary. Use view-angle reflectance, with modest face-on reflections and stronger ones near grazing angles. Keep opaque mullions and near objects in front of transmitted content. During the side orbit, fall back to an offscreen rendering of the procedural room or analytic scene intersection if a reflected object leaves the screen. Avoid black borders at the viewport edge. A useful starting glass index is about 1.5. Keep clean, face-on panes close to smooth and broaden only the dirty or deliberately frosted regions. Thickness belongs in the scene's length units.

## Daylight and reflections

Set the sun high enough to pass through the coloured glass onto the bench. Project tint and opaque lead shadows along the actual sun direction onto the drawing, respecting the easel's current transform. Use neutral sky fill so the surrounding white paper and the print beneath remain legible.

Locate the direct sunlight footprint by intersecting rays from the moving panel along a fixed sun vector with the actual paper or bench plane. Use the same coloured regions and opaque came mask to modulate the direct term. Preserve neutral sky fill in projected shadows and leave paper beyond the footprint white.

Work in linear light. Give the sun a finite angular size and use the stated openings, roof or outdoor sky to shape the daylight. Where direct sun is specified, let shadow edges sharpen near their caster and widen with distance. Use restrained contact darkening only at real joins. Match the generated outside world in reflections to the direction and colour of the actual daylight. Lock exposure and white balance for the full loop and orbit, then tone-map once for display.

## Motion, contacts and timing

In a 14-second cycle the conservator tilts the easel a few degrees, holds it, and returns it to its first angle. Keep both panel clamps closed, lock the paper corners under weights and rotate the handwheel and its short linkage with the motion.

In 14 s tilt the easel by a few degrees, dwell and return. Locate its pivot above the feet so the panel clears the drawing. Attach clamps, coloured pieces and came to this assembly. Drive the wheel and linkage from that tilt, with the feet and paper weights firmly rooted to the stationary bench.

Where the shadow crosses from paper to bare bench, intersect each receiving height separately. Use the actual sun-facing panel orientation and keep sky-fill illumination independent of the direct coloured transmission.

Use one region map for the lead topology, coloured glass and full-size working drawing. For a bench fragment, intersect its sun ray with the panel plane and convert the hit to panel-local coordinates. If the intersection misses the glass, use ordinary direct sun. If it crosses opaque lead, remove only the direct contribution. For coloured glass, attenuate the direct term by the local transmittance. Separately evaluate the panel seen by the camera, with its own reflection of the studio. Tilting the easel must alter the footprint on the desk.

Use a single deterministic elapsed-time source. Evaluate the action with u = (elapsed modulo 14) / 14. Bind transforms, deformation, material phase and event timing to that value. Evaluate each pose directly or replay a precomputed periodic solution. Pausing or throttling the tab must not introduce integration drift. At the wrap, match both pose and velocity, including child transforms and shader normals. An endpoint reached at nonzero speed continues into the next frame without an extra hold.

## Three frames to design around

- 0 s — align one red patch near a black outline on the paper and leave the source leaf visible above it.
- 7 s — hold the tilt, with the coloured patch displaced and the lead shadow still bordering it.
- 14 s — the source frame and patch recover their registration while the paper weights stay fixed.

## Camera, cinematic mode and controls

On the far orbit side show the easel's bearings, clamp pads and the thickness of the glass edge. For the opening shot choose an angle at which a source red leaf and its light patch are visibly separate while the paper drawing remains legible beneath the patch.

Start playback immediately in the saved fixed view. Hold the camera perfectly still until a deliberate camera input. **C / Cinematic** starts a slow 360° orbit around the entire miniature, taking exactly 28 seconds, or two 14-second action loops. Use a stable up vector and a camera phase independent of the wrapped action phase. Keep the complete moving envelope in frame. Start the orbit from the current view with smooth easing, and restore the exact saved composition when Cinematic is switched off.

A deliberate drag or scroll enters manual inspection. Orbit about the same subject and clamp zoom before the near plane cuts the foreground. Return to a steady view on release. **Space** pauses or resumes scene and cinematic time together. **R / Reset View** restores time zero, the opening lens, the saved pose and fixed-camera playback. Treat a wall that obscures the back view as a removable cutaway. Fade the obstructing panel while keeping its daylight occlusion stable. Retain the subject geometry, supporting props and their shadows through the fade.

Put small **CINEMATIC** and **RESET VIEW** controls in the lower right, with keyboard equivalents and a discreet “Click for sound” hint. Fade the controls after about ten seconds of inactivity and wake them on pointer movement or keyboard focus. Keep the title in the browser tab and the picture clear of captions. Let only actual buttons consume pointer events.

## Original sound

Use sparse original strings and soft studio air. Synthesize a little handwheel-thread friction on the tilt and a slight bench resonance as it eases into the stop. The glass remains firmly clamped and should not ring like loose panes during the motion.

Generate the score, ambience and effects with Web Audio oscillators, filtered seeded noise and shaped gain envelopes. Start or resume the AudioContext on the first click or tap and join the current scene phase. Place local action cues at the part making the sound and use the rendered camera orientation for stereo position. Fit the complete musical phrase into the 14 s action loop using whole bars. Repeat that score twice during each cinematic circuit. Crossfade noise beds at their boundary. Pause or reset the audio transport with the scene, allow a short gain ramp to prevent clicks, and do not create a second set of voices after a reset. Log sound activation and timestamped action cues once per actual event, never once per animation frame.

## Rendered checks

**Opening-frame check.** At opening size distinguish coloured sheets seen edge-on, the hero panel and the rolled cartoon wall. At full size follow the red leaf motif from template to glass to light on the paper. Keep all supporting glass away from the hero projection.

Capture the fixed opening frame with the interface faded, before using zoom or Cinematic. At a 480 × 270 thumbnail, identify the subject and the two supporting shapes named in the check above. At 1280 × 720 verify that at least three specified objects from each of the first five groups can be picked out in that same shot. During the orbit, check all five items in each of the six groups, their contact with the set, and their clearance from the animated subject. If an area reads as bare flooring, a blank wall or a closed box when its furnishings should be visible, re-stage the pieces, open the shelving or improve the daylight, then render and inspect the fixed shot again.

A red leaf's projected patch should slide across a stationary black line on the drawing and return. From the fixed view, the viewer must be able to see the source leaf, its lead border and its moving coloured light at the same time.

Freeze the red leaf directly over a black drawing line, then at the far tilt. The coloured footprint should slide while the paper line stays still, and an opaque lead shadow should border the patch. View the same paused instant from the rear and verify that the projection stays in the same place on the paper.

You must test the actual rendered HTML in **local headed Chromium**, using browser MCP or Playwright with a visible browser. Open the file directly from disk. Disable network access before reload and watch for page errors, missing resources, shader compile failures and WebGL errors. Wait for a painted frame. Inspect the composition at 1280 × 720 and at a portrait size such as 390 × 844. Verify the original shot stays still while the subject moves, all important shapes fit, and a foreground control never obscures the action after fading.

Inspect the three reference states above and watch a complete 14 s action cycle. Compare fixed-camera renders at 0 and 14 s under identical conditions, then inspect one frame on either side of the seam to catch a repeated frame, velocity jump or flickering surface. A paused test clock may expose exact times to the browser tools. Run **Cinematic** for its full 28 s circuit, inspect the back quarter and check that it passes the starting azimuth once. Exercise pause/resume, a manual inspection, Cinematic exit and Reset View. After the first click, check event logs against the visible actions and make sure a second click does not start a duplicate soundtrack. Correct visible failures and repeat the affected check. Claim only checks actually observed.

## Single-file HTML delivery

Draw everything in code, including reflections, environment, textures, markings, geometry, light and sound. You may use any rendering library or native browser graphics API, with the complete runtime, shaders, styles and dependencies embedded in the delivered HTML. Generate all visual and audio assets at runtime from code. Exclude CDNs, URL imports, network fetches, downloaded fonts and prebuilt images, HDRIs, models or recordings, including base64 copies. Keep procedurally generated detail repeatable with a fixed seed. Render at antialiased display resolution with a full-window canvas. Keep materials continuous on resize and exclude pixelation, dithering filters, watermarks and postprocessing that obscures the miniature.

Deliver only the complete, offline HTML source beginning with `<!doctype html>` and ending with `</html>`, with zero startup console errors.
