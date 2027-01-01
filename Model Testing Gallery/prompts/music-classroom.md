# Music Classroom

Create one complete, self-contained HTML file rendering **Music Classroom** as a photorealistic, real-time 3D miniature in daylight. Open on the fixed composition described below. Build the entire scene in code. Use the suggested dimensions as modelling targets and keep proportions, material scale and clearances consistent from every angle.

## Furnish the scene

Make the room look as though rehearsal ended five minutes ago. The empty seats, open music and parked instruments should tell the story. A large bass drum and a rack of string instruments fill the back half, framing the bright vibraphone and its visible rotating discs.

Build all six groups below as part of the miniature. In the fixed opening shot, show the first five in overlapping foreground, middle-distance and background layers. Give each a recognisable silhouette. Use the last group to furnish the reverse side seen during the orbit. Place the dominant subject and the largest piece in each group before adding material effects. Have every group in place on the first fully rendered frame. Keep the named fittings, stock and loose objects physically present when seen from the side. If the build budget gets tight, simplify repeated meshes and instance stock while retaining the different silhouettes and occupied surfaces.

- **Classroom entrance.** Place an instrument-case trolley, a board with named coat pegs, a music bag with two books showing, a stack of folding seat pads, and a rubber doorstop on a cord. Turn one case on its edge to show its shaped outline. Keep the doorway and the view through to the floor free of people.
- **Vibraphone station.** Include a compartmented mallet roll, a spare felt damper strip, a shallow tray of suspension cord, a tuning chart on the side of the cart, and a pair of wire brushes in a cloth sleeve. Store these on a small fixed cart beside the frame. Keep the single featured mallet on its wool pad where the original composition places it.
- **Percussion wall.** Model a concert bass drum in a tilting cradle, a rack of frame drums, a folded cymbal stand, a triangle and beater on hooks, and a drawer for small shakers. Aim the bass drum head toward the rear window so its rim outlines the pale circle. All these instruments remain still and silent.
- **String and score corner.** Build two cellos on a padded floor rack, a shallow bow cabinet, a pigeonhole bank of score folders, a metronome under a dust cover, and a return shelf for music stands. Nest the cellos carefully between padded yokes with their endpins supported. Tilt a score folder open at the return shelf.
- **Teacher's wall.** Show a broad stave board with a half-erased phrase, a shelf of chalk and eraser, a class clock, two cork-faced acoustic panels, and a framed rehearsal notice. Draw the phrase in code and keep it secondary in contrast. Leave a section of quiet wall behind the nearest resonator rims.
- **Window and corridor return.** Include a radiator under the sash, a second door with wired glass, a low corridor bench, a shallow cabinet of instrument covers, and a high transom opening onto the hall. Put a folded cover halfway into the actual cabinet. The rear orbit should reveal daylight entering through the sash and a sliver of the furnished corridor.

**Evidence of use.** Leave the last pencilled phrase on a score page tucked into a stand tray, corresponding to a few large notes on the stave board. Leave a gap on the instrument shelf for the mallet on its wool pad. Keep the room unoccupied, with the instruments and chairs telling the rehearsal story. Ground any supporting figures or parked equipment at their actual contact points. Keep additional activity within the original closed loop.

## Fixed camera and composition

Frame an unoccupied school music room after a morning rehearsal, with instruments and scores still laid out. A vibraphone occupies the centre, a music stand casts a long shadow, and one mallet sits diagonally on a wool pad. Look from the audience side and high enough to see into the nearest resonator openings beneath the gold bars.

Use a 30° elevated orthographic view. Angle the instrument so the nearest row of resonator mouths is visible through the gap beside the bars. Frame the cutaway as one complete miniature. Give exposed floors and walls thickness. Keep the narrow surround outside the built scene. Compose for 16:9 and preserve the full shot when the window is resized.

Set a waist-high vibraphone a short distance from the east windows. Angle its two bar rows so the nearer resonator mouths can be seen under their overhang. Put the folded music stand to one side and the stacked chairs against the wall. Park the single mallet on a wool pad well clear of the pedal and moving shaft.

Keep parallel edges parallel. Fit the orthographic vertical span from the projected bounds of the complete slice at the specified elevation. Save the resulting span, target and camera quaternion as the reset pose. Compose the full 16:9 picture first. On a narrow screen reserve the missing aspect space outside the populated 16:9 composition. Keep the same sightline, contact points and cut edges visible.

Fit the populated footprint close to the opening frame, roughly 82–90% of its limiting dimension at 16:9, with a narrow border outside the set. Hold the prescribed camera angle and the subject’s apparent size. Bring adjacent scenery inward, step down tall foreground props, or place the next bay through a real opening if all the stock initially forces a wider lens. Reserve clear space for the specified action, sightline and paths. Group the perimeter stock at multiple heights. Give storage racks side panels, intermediate shelves and occupied lower levels. Keep daylight strong enough to distinguish their contents. Use instanced meshes and varied profiles for repeated stock while preserving the six distinct groups.

## Geometry, supports and surroundings

Graduate the bar lengths by pitch and support them on cords through their nodes. Hang two rows of resonator tubes below, with a row of butterfly discs on shafts across their mouths. Model the motor housing, belt guard, damper felt, worn pedal and the chairs stacked on the back wall beside the occupied instrument racks.

Use different roughness along and across the brushed bars. Sample a procedural window reflection with the same orientation as the real window shadows.

Graduate the bars and their corresponding tubes together. Expose the suspension cord where it passes through the holes in two near bars. Bore the tube mouths, give them thin rolled edges and put each butterfly disc on the actual line of its shaft. Allow a little clearance around the disc perimeter throughout its turn.

## Materials and surface detail

Distinguish anodised gold bars, duller tube interiors, the dark stationary damper felt and the wool-bound mallet. Orient brush marks along each bar's length. Perforate the stand with true openings in its lit silhouette and avoid subpixel hole noise in more distant orbit views.

Make the thin bar edges and resonator mouths carry silhouettes in geometry. Reduce the contrast of fine axial brush marks and the weave on the mallet head at the default distance. Filter the stand's perforations by their projected width while preserving the open area casting its shadow. A graphite-dark ring at the nearest tube mouth provides a fixed outline for the moving butterfly. Check the tube interior at its brightest and darkest aperture phases. Choose foreground segment counts by silhouette curvature and use instancing for exact repeated parts. Check repeated gaps at both device pixel ratios 1 and 2, with a modest shadow bias that preserves the thinnest visible separations.

## Daylight and reflections

Bring midmorning sun into the room through tall, clear east windows. Let the bars reflect the long mullions at narrow grazing angles, and use pale painted walls to illuminate the resonator tubes. Cast the music stand's perforated shadow onto the floor close enough that the individual openings remain visible.

Align a bright window mullion so it appears elongated along a stationary bar. Light the tube interiors indirectly and let the rotating disc modulate their openings and shadows. The music stand shadow should retain small readable holes near its feet and soften farther away.

Work in linear light. Give the sun a finite angular size and use the stated openings, roof or outdoor sky to shape the daylight. Where direct sun is specified, let shadow edges sharpen near their caster and widen with distance. Use restrained contact darkening only at real joins. Match the generated outside world in reflections to the direction and colour of the actual daylight. Lock exposure and white balance for the full loop and orbit, then tone-map once for display.

## Motion, contacts and timing

In 12 seconds the motor turns the two coupled shafts through six revolutions. Rotate every disc rigidly about the shared axis of its row. Give the small drive pulley a matching integral rotation and keep the still mallet and bars entirely clear of the moving parts.

Six turns over 12 s correspond to one shaft revolution in 2 s. At a tube the projected opening repeats twice per revolution. Use that difference to distinguish the marked shaft phase from the disc's visual symmetry. Drive both rows from the same motor phase and pick a compatible pulley ratio. Leave the mallet and resonating bars fully still.

Set the support shaft through the centre of each circular disc with radial clearance to the tube. Attach the nearest mark to the disc material, so its full rotation stays distinguishable from the twice-per-turn change in open area.

Establish a true spindle before adding anything visually eccentric. Build the visible rim in the plane perpendicular to its axis and assign shaft, paint marks, attached features and their shadows to the rotating part. Bearings and surrounding housings stay in the fixed frame. Evaluate angle from integrated travel or a closed phase and carry its derivative into the sound. For a rotating pattern that approaches the pixel spacing, filter the pattern's contrast in screen space. A sharp stationary bracket beside the turning feature gives the eye a stable reference at both wide and close views.

Use a single deterministic elapsed-time source. Evaluate the action with u = (elapsed modulo 12) / 12. Bind transforms, deformation, material phase and event timing to that value. Evaluate each pose directly or replay a precomputed periodic solution. Pausing or throttling the tab must not introduce integration drift. At the wrap, match both pose and velocity, including child transforms and shader normals. An endpoint reached at nonzero speed continues into the next frame without an extra hold.

## Three frames to design around

- 0 s — place one marked disc broadside across a tube, with the unstruck bar still over it.
- 0.5 s — the same disc presents its edge to the opening after a quarter shaft turn.
- 2 s — its mark completes one rotation, the first of six before the scene repeats at 12 s.

## Camera, cinematic mode and controls

Use the window-side orbit to expose the drive belt and cross-shafts. From the fixed camera keep one near tube mouth, the gold bar above it and the dark felt visible together. The reverse shot should show the pedal linkage parked under the frame.

A deliberate drag or scroll enters manual inspection. Orbit about the same subject and clamp zoom before the near plane cuts the foreground. Return to a steady view on release. **Space** pauses or resumes scene and cinematic time together. **R / Reset View** restores time zero, the opening lens, the saved pose and fixed-camera playback. Treat a wall that obscures the back view as a removable cutaway. Fade the obstructing panel while keeping its daylight occlusion stable. Retain the subject geometry, supporting props and their shadows through the fade.

## Rendered checks

**Opening-frame check.** At small size identify glowing metal bars, one round drumhead and two cello profiles. At full size see the score folders and spare mallet roll. Check that all added instruments remain at rest while only the vibraphone motor and discs move.

Capture the fixed opening frame with the interface faded, before using zoom or Cinematic. At a 480 × 270 thumbnail, identify the subject and the two supporting shapes named in the check above. At 1280 × 720 verify that at least three specified objects from each of the first five groups can be picked out in that same shot. During the orbit, check all five items in each of the six groups, their contact with the set, and their clearance from the animated subject. If an area reads as bare flooring, a blank wall or a closed box when its furnishings should be visible, re-stage the pieces, open the shelving or improve the daylight, then render and inspect the fixed shot again.

From the chosen angle, the nearest tube mouths should change from visibly open to almost covered while individual bars remain stationary. Preserve the dark felt line under the bars and the rounded edge highlights that separate neighbouring metal surfaces.

Freeze a selected disc face-on and edge-on half a second apart. The tube opening should change area and the highlight on the fixed bar above should remain stationary. Inspect both rows for clearance from their rims and compare the marked shaft at 0 and 12 s.

You must test the actual rendered HTML in **local headed Chromium**, using browser MCP or Playwright with a visible browser. Open the file directly from disk. Disable network access before reload and watch for page errors, missing resources, shader compile failures and WebGL errors. Wait for a painted frame. Inspect the composition at 1280 × 720 and at a portrait size such as 390 × 844. Verify the original shot stays still while the subject moves, all important shapes fit, and a foreground control never obscures the action after fading.

Inspect the three reference states above and watch a complete 12 s action cycle. Compare fixed-camera renders at 0 and 12 s under identical conditions, then inspect one frame on either side of the seam to catch a repeated frame, velocity jump or flickering surface. A paused test clock may expose exact times to the browser tools. Run **Cinematic** for its full 24 s circuit, inspect the back quarter and check that it passes the starting azimuth once. Exercise pause/resume, a manual inspection, Cinematic exit and Reset View. After the first click, check event logs against the visible actions and make sure a second click does not start a duplicate soundtrack. Correct visible failures and repeat the affected check. Claim only checks actually observed.

## Single-file HTML delivery

Draw everything in code, including reflections, environment, textures, markings, geometry, light and sound. You may use any rendering library or native browser graphics API, with the complete runtime, shaders, styles and dependencies embedded in the delivered HTML. Generate all visual and audio assets at runtime from code. Exclude CDNs, URL imports, network fetches, downloaded fonts and prebuilt images, HDRIs, models or recordings, including base64 copies. Keep procedurally generated detail repeatable with a fixed seed. Render at antialiased display resolution with a full-window canvas. Keep materials continuous on resize and exclude pixelation, dithering filters, watermarks and postprocessing that obscures the miniature.

Deliver only the complete, offline HTML source beginning with `<!doctype html>` and ending with `</html>`, with zero startup console errors.

DO NOT TOUCH OR LOOK AT ANY FILES OUTSIDE THIS WORKSPACE OR IN ANY OTHER DSH WORKSPACES. DO NOT READ OR COPY CODE FROM ANY OTHER WORKSPACES.