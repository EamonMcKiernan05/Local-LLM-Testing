# Map Room

Create one complete, self-contained HTML file rendering **Map Room** as a photorealistic, real-time 3D miniature in daylight. Open on the fixed composition described below. Build the entire scene in code. Use the suggested dimensions as modelling targets and keep proportions, material scale and clearances consistent from every angle.

## Furnish the scene

Make the stereoscope the centre of a busy coastal survey office. A wall of shallow plan drawers occupies one side, a tripod-mounted survey instrument the other. Rolled sheets, mounted field equipment and a view of the coast outside should explain where the two desk prints came from.

Build all six groups below as part of the miniature. In the fixed opening shot, show the first five in overlapping foreground, middle-distance and background layers. Give each a recognisable silhouette. Use the last group to furnish the reverse side seen during the orbit. Place the dominant subject and the largest piece in each group before adding material effects. Have every group in place on the first fully rendered frame. Keep the named fittings, stock and loose objects physically present when seen from the side. If the build budget gets tight, simplify repeated meshes and instance stock while retaining the different silhouettes and occupied surfaces.

- **Near cabinet end.** Place a low trolley carrying two map tubes, a brass tube cap on a tether, a rack of folded field boards, a worn stool with a foot rail, and a wide folio resting on edge. Open one tube enough to show its rolled paper end. Tilt the folio against the trolley and keep the desk sightline clear over it.
- **Cartographer's desk.** Include a divider compass resting in a groove, a flat triangular scale, a brass magnifier, a wax-pencil tray, and a pair of acetate overlays with registration crosses. Align the crosses on a shelf off the prints. Keep the two aerial sheets, their weights and the travel of the stereoscope as the open central working area.
- **Survey instrument station.** Model a tripod-mounted theodolite, a jointed levelling staff stored upright, a wooden instrument case with felt cutouts, a leather field notebook, and a folded canvas instrument hood. Set the tripod against the brighter side wall with two feet visible. Show the matching empty shape in the open fitted case beneath it.
- **Plan-storage wall.** Build a bank of flat-file drawers, a map rack with wooden hanging strips, a deep pigeonhole of rolled plans, a coastline relief panel, and a shelf of bound tide tables. Leave one drawer partly pulled out with a folded plan at its lip. Give the relief panel a coastline resembling the geometry visible on the two prints.
- **Window onto the survey coast.** Show a strip of harbour parapet, a small white signal post, two pitched roofs, a curving shore road, and a distant low headland. Reuse recognisable shapes from the procedural survey terrain for this narrow window view. Give the roofs and parapet depth and restrain their contrast behind the desk.
- **Office return.** Include a paper guillotine with its arm secured, a drying rack for prints, a wall rail of bulldog clips, a wastebasket of rolled offcuts, and a coat peg carrying a field satchel. Stage these as the next step after printing. Let the orbit reveal the spaces between the drying slots and the flat backs of the prints.

**Evidence of use.** Pin a contact sheet showing the same coastal survey strip beside the drying rack. Match the shapes of two roof ridges and a bend of road across window, prints and map. If open harbour water is visible outside, build it as one fixed connected surface sealed to its quay. The printed water remains ink on paper. Ground any supporting figures or parked equipment at their actual contact points. Keep additional activity within the original closed loop.

## Fixed camera and composition

Stage a coastal survey office around an old optical stereoscope and two overlapping aerial survey prints. Look diagonally over a drawer cabinet toward a seated cartographer, with enough tabletop showing to recognise a shoreline, a row of roofs and a road that appear on both prints.

Use a 36° elevated long-lens view across the desk. Leave both print borders visible and angle the instrument frame away from the gap between the two drawings. Frame the cutaway as one complete miniature. Give exposed floors and walls thickness. Keep the narrow surround outside the built scene. Compose for 16:9 and preserve the full shot when the window is resized.

Use a broad survey table with shallow map drawers underneath, the stereoscope at its centre and a long straightedge set aside. Arrange two separate prints under low brass weights. Both must show a recognisable bend in the coast, a road junction and a pair of roofs. Angle the rear cabinet and cartographer so their silhouettes leave both white paper margins open.

Use a long-lens perspective with roughly 20–27° vertical field of view. Move the camera back until the entire miniature fits. Keep the specified downward viewing angle independent of the lens angle. Compose the full 16:9 picture first. On a narrow screen reserve the missing aspect space outside the populated 16:9 composition. Keep the same sightline, contact points and cut edges visible.

Fit the populated footprint close to the opening frame, roughly 82–90% of its limiting dimension at 16:9, with a narrow border outside the set. Hold the prescribed camera angle and the subject’s apparent size. Bring adjacent scenery inward, step down tall foreground props, or place the next bay through a real opening if all the stock initially forces a wider lens. Reserve clear space for the specified action, sightline and paths. Group the perimeter stock at multiple heights. Give storage racks side panels, intermediate shelves and occupied lower levels. Keep daylight strong enough to distinguish their contents. Use instanced meshes and varied profiles for repeated stock while preserving the six distinct groups.

## Geometry, supports and surroundings

Generate one small terrain and building layout in code and render it from two slightly offset overhead positions into the survey photographs. Add paper margins, register marks and faint grain in paper coordinates. Make the stereoscope's lenses, folding feet and adjustable carriage real geometry with visible clearance above the prints.

Generate the stereo pair with parallel camera axes and a small lateral baseline. Reuse identical terrain, roof heights and illumination in both procedural renders.

Construct the survey relief with raised roofs, a sloping field and a cut shoreline. Render the pair once under the same light from two parallel, slightly separated perspective cameras. Use matched intrinsics and register the ground plane in the two prints so a chimney and its ground-level footprint exhibit different disparity.

## Materials and surface detail

Keep paper grain and register marks fixed to each sheet. Let brass dial rims catch a thin reflection and softly scuff the steel rail in the region reached by the carriage. Give the stereoscope lenses thickness and put a narrow rim shadow on the housing. Shelf drawer pulls should project beyond the fronts.

Create all printed markings on a local procedural surface, at enough resolution for the nearest allowed camera distance. Keep ink, paper grain and the surrounding material in separate channels. Use mipmaps or analytic filtering to preserve line weights at steep viewing angles. Offset raised edges and thickness physically so the sheet or printed face can cast a narrow contact shadow. Where an object sits over a marking, let actual visibility and shadow govern the result. Inspect the stationary ink while moving the camera to catch texture swimming or raster crawl. Give the printed content a border of its own paper colour in the texture atlas and generate mip levels to protect that border. Use separate edge geometry only where its thickness affects silhouette or shadow.

## Daylight and reflections

Set the room in bright northerly daylight with a warmer band of direct sun grazing the drawer pulls. Keep the prints matte and evenly lit for reading. The two eyepieces should carry small matching reflections of the window grid, and the burnished carriage should catch a longer one.

Use even north-window illumination over both drawings, with a separate narrow sunlight strip on the pulls. Choose an overhead-photo light direction that makes roofs readable within the prints. Bake the survey lighting into the prints and let the real corner weights cast shadows from the room window.

Work in linear light. Give the sun a finite angular size and use the stated openings, roof or outdoor sky to shape the daylight. Where direct sun is specified, let shadow edges sharpen near their caster and widen with distance. Use restrained contact darkening only at real joins. Match the generated outside world in reflections to the direction and colour of the actual daylight. Lock exposure and white balance for the full loop and orbit, then tone-map once for display.

## Motion, contacts and timing

Over 12 seconds the cartographer slides the stereoscope along its short guide rail, pauses above the corresponding roofs and returns it to its first position. Pin both prints under corner weights. Solve one arm to the carriage grip and leave the other hand beside the stationary ruler.

Slide the viewing carriage 5–7 cm along a rigid guide, centre it over the corresponding roofs at the 12 s cycle's dwell, then return. Keep the moving instrument feet or pads in their guide paths just above the prints. Move the grip with the wrist and keep the four paper corners directly under their weights.

Use a light chimney and dark road junction as a stereo pair within the stereo pair. Align the road junction first and inspect the residual sideways offset of the raised chimney to verify genuine relief in the generated survey prints.

Define the guide as a line in the stationary frame, with a physical upper and lower limit. Derive the moving assembly from one scalar coordinate along that line. Evaluate the grip, fittings, cable ends and cast shadows after applying that transform. Compute maximum travel using the nearest actual moving surface, then check the full swept volume against its surroundings. Use continuous position and speed through approach and departure and leave a few legible frames at a specified dwell. Inspect the back of the mechanism, where a bracket offset can reveal hidden drift.

Use a single deterministic elapsed-time source. Evaluate the action with u = (elapsed modulo 12) / 12. Bind transforms, deformation, material phase and event timing to that value. Evaluate each pose directly or replay a precomputed periodic solution. Pausing or throttling the tab must not introduce integration drift. At the wrap, match both pose and velocity, including child transforms and shader normals. An endpoint reached at nonzero speed continues into the next frame without an extra hold.

## Three frames to design around

- 0 s — the two prints overlap on the table and the carriage sits at the near rail mark.
- 6 s — the eyepieces are over the corresponding roofs and all paper corners remain weighted.
- 12 s — the carriage feet return to their original shadows with the same small roof disparity.

## Camera, cinematic mode and controls

On the far orbit quarter reveal the thickness of the printed sheets and instrument feet. The opening angle should show enough roof detail on both pieces of paper to compare parallax even when neither eyepiece is directly under the camera.

A deliberate drag or scroll enters manual inspection. Orbit about the same subject and clamp zoom before the near plane cuts the foreground. Return to a steady view on release. **Space** pauses or resumes scene and cinematic time together. **R / Reset View** restores time zero, the opening lens, the saved pose and fixed-camera playback. Treat a wall that obscures the back view as a removable cutaway. Fade the obstructing panel while keeping its daylight occlusion stable. Retain the subject geometry, supporting props and their shadows through the fade.

## Rendered checks

**Opening-frame check.** At thumbnail size see the stereo desk, survey tripod and flat-file wall. At normal size recognise the same roof pair in the window and the aerial prints. The cartographer's hands and both photograph borders should remain readable against this fuller room.

Capture the fixed opening frame with the interface faded, before using zoom or Cinematic. At a 480 × 270 thumbnail, identify the subject and the two supporting shapes named in the check above. At 1280 × 720 verify that at least three specified objects from each of the first five groups can be picked out in that same shot. During the orbit, check all five items in each of the six groups, their contact with the set, and their clearance from the animated subject. If an area reads as bare flooring, a blank wall or a closed box when its furnishings should be visible, re-stage the pieces, open the shelving or improve the daylight, then render and inspect the fixed shot again.

The recognisable roof cluster should have the small viewpoint offset expected between the two prints. The paper must stay flat as the instrument passes over it, and the four small support shadows should move together without drifting through the paper.

Pick one roof ridge, chimney base and road intersection on each print. Inspect the scene closely to confirm viewpoint disparity changes with height while lighting and geography match. During the carriage dwell verify the roof features remain registered to the paper and four support shadows follow the instrument.

You must test the actual rendered HTML in **local headed Chromium**, using browser MCP or Playwright with a visible browser. Open the file directly from disk. Disable network access before reload and watch for page errors, missing resources, shader compile failures and WebGL errors. Wait for a painted frame. Inspect the composition at 1280 × 720 and at a portrait size such as 390 × 844. Verify the original shot stays still while the subject moves, all important shapes fit, and a foreground control never obscures the action after fading.

Inspect the three reference states above and watch a complete 12 s action cycle. Compare fixed-camera renders at 0 and 12 s under identical conditions, then inspect one frame on either side of the seam to catch a repeated frame, velocity jump or flickering surface. A paused test clock may expose exact times to the browser tools. After the first click, check event logs against the visible actions and make sure a second click does not start a duplicate soundtrack. Correct visible failures and repeat the affected check. Claim only checks actually observed.

## Single-file HTML delivery

Draw everything in code, including reflections, environment, textures, markings, geometry, light and sound. You may use any rendering library or native browser graphics API, with the complete runtime, shaders, styles and dependencies embedded in the delivered HTML. Generate all visual and audio assets at runtime from code. Exclude CDNs, URL imports, network fetches, downloaded fonts and prebuilt images, HDRIs, models or recordings, including base64 copies. Keep procedurally generated detail repeatable with a fixed seed. Render at antialiased display resolution with a full-window canvas. Keep materials continuous on resize and exclude pixelation, dithering filters, watermarks and postprocessing that obscures the miniature.

DO NOT TOUCH OR LOOK AT ANY FILES OUTSIDE THIS WORKSPACE OR IN ANY OTHER DSH WORKSPACES. DO NOT READ OR COPY CODE FROM ANY OTHER WORKSPACES.