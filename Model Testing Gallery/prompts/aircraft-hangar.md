# Aircraft Hangar

Create one complete, self-contained HTML file rendering **Aircraft Hangar** as a photorealistic, real-time 3D miniature in daylight. Open on the fixed composition described below. Build the entire scene in code. Use the suggested dimensions as modelling targets and keep proportions, material scale and clearances consistent from every angle.

## Furnish the scene

Look down the near wing into a working club hangar. A blue fabric-repair bench rises behind the tail, and a red-and-white windsock rises above the apron beyond the open door. Leave the wingtip and the mechanic silhouetted between these two groups.

Build all six groups below as part of the miniature. In the fixed opening shot, show the first five in overlapping foreground, middle-distance and background layers. Give each a recognisable silhouette. Use the last group to furnish the reverse side seen during the orbit. Place the dominant subject and the largest piece in each group before adding material effects. Have every group in place on the first fully rendered frame. Keep the named fittings, stock and loose objects physically present when seen from the side. If the build budget gets tight, simplify repeated meshes and instance stock while retaining the different silhouettes and occupied surfaces.

- **Apron threshold.** Place a two-wheeled towbar cart, a pair of nested wheel chocks, a grated drain channel, a flush tie-down ring, and a short marker cone with a weighted base. Stand the towbar diagonally against the jamb. The drain divides indoor tyre dust from the lighter, grooved apron concrete.
- **Cockpit service step.** Include a low padded boarding stool, a folded harness bag, a paper flight log with a clip, a headset with coiled lead, and a shallow enamel fastener dish. Keep the stool on the mechanic's side. Cradle the headset on the stool's lower rail and hang the harness bag clear of the control surface.
- **Fabric-repair bench.** Model a rib-shaped plywood jig, a clamped fabric sample frame, a roll of cream covering cloth, a spool of red finishing tape, and a task lamp with a jointed arm. Hang the jig upright so its wing section is visible over the tabletop. Turn the roll end toward the viewer and unroll one palm-width of its material onto the bench.
- **Rear storage bays.** Build three differently sized padded wing bags, a wall rack of long clamps, a slotted drying rack for painted strips, a handled cabinet of labelled drawers, and a stepladder on wall hooks. Stagger the bays by height. Leave one clamp missing above the bench and put a strip matching the glider's red paint in the drying rack.
- **Airfield beyond the door.** Show a windsock on a short mast, a section of low boundary fence, a narrow windsock inspection gate, a tiedown bollard, and the corner of a corrugated clubhouse with a window. Put these on a shallow apron extension. Bend the fabric windsock into a fixed resting shape and keep its mast away from both wingtip silhouettes.
- **Behind the door track.** Include a door-chain pocket, a ribbed motor cover, a breaker cabinet with a handle, a tubular conduit bend, and a wheeled work-light stand. Mount the chain and conduit on the fixed column. The orbit should show where the roller housing bears on the wall and where the work light parks beneath it.

**Evidence of use.** Match a small chalk registration mark on the rib jig to a pencil mark on the cloth sample. Lay a short red tape offcut on the padded stool, with a cut end matching the roll at the bench. The cockpit work, repair bench and supply area should look like parts of the same morning's inspection. Ground any supporting figures or parked equipment at their actual contact points. Keep additional activity within the original closed loop.

## Fixed camera and composition

Cut away the near wall of a small airfield hangar to reveal a cream-and-red fabric glider undergoing a control check. Look along its near wing toward the cockpit and tail. Place a mechanic at the cockpit and use a rolled door, tow dolly and a strip of sunlit apron to establish the hangar's scale.

Use a 27° elevated view with mild perspective. Set the glider at a shallow angle to the door and leave room at both wingtips for their silhouettes. Frame the cutaway as one complete miniature. Give exposed floors and walls thickness. Keep the narrow surround outside the built scene. Compose for 16:9 and preserve the full shot when the window is resized.

Lay out a 16 × 11 m shed around a 12 m glider. Leave a walking aisle outside the near tip. Set the dolly against the jamb, a chock before the main wheel and a low shelf of folded wing covers behind the tail. A recessed door track should divide the dusty interior slab from the brighter apron. Look along the near wing and leave daylight showing through the angle between tailplane and fin.

Fit the populated footprint close to the opening frame, roughly 82–90% of its limiting dimension at 16:9, with a narrow border outside the set. Hold the prescribed camera angle and the subject’s apparent size. Bring adjacent scenery inward, step down tall foreground props, or place the next bay through a real opening if all the stock initially forces a wider lens. Reserve clear space for the specified action, sightline and paths. Group the perimeter stock at multiple heights. Give storage racks side panels, intermediate shelves and occupied lower levels. Keep daylight strong enough to distinguish their contents. Use instanced meshes and varied profiles for repeated stock while preserving the six distinct groups.

## Geometry, supports and surroundings

Loft the fuselage through cross-sections. Shape both wings with a thick leading edge, thin trailing edge and subtle fabric sag between ribs. Make the ailerons separate geometry with a visible hinge line. Support the glider at its main wheel and tail skid with a padded trestle under one wing.

Put each control surface pivot on the line connecting its two hinge pins. Use the wing-section geometry to determine the cutout around the moving surface.

Give the wing six clearly readable fabric bays in the closest half. Loft the rib sections along a spar, keep the leading edge smooth and sag the fabric modestly between the ribs aft of it. Split the moving trailing edge out of that surface. Carry the painted stripe across both parts in the neutral pose before storing each half in its own local coordinates.

## Materials and surface detail

Show cotter ends on the hinge fittings, a seam around the clear canopy and rubbed paint on the cockpit sill where people climb aboard. Let the wing weave dissolve into a satin finish at normal viewing distance. Place dark tyre contact only below the loaded wheel and flatten the trestle padding where the wing rests.

Generate fine detail in the material's manufacturing direction. A cloth, furrow, fibre or timber grain follows the local cut, weave or fold, including across a curved edge. Where a strand affects the foreground silhouette, give it geometry or a stable coverage treatment. Inside a distant surface use filtered directional colour and roughness. Fade these representations together over projected feature width and preserve average brightness through the transition. Inspect moving shadows as well as lit detail to catch a high-frequency pattern that still flickers in a downsampled shadow map. Measure the widest nearby strand or weave repeat against its expected screen width. Fade individual coverage smoothly as the feature approaches one pixel and preserve its contribution to the averaged material.

## Daylight and reflections

Use summer morning sunlight through the wide hangar door. The near wing should cross from cool roof shadow into sun. Let a little warm light transmit through the thinnest fabric, and reflect the bright doorway in the canopy while retaining a view of the cockpit rim.

Use the rectangular hangar opening as a broad reflected shape on the canopy. Let the same roof beam cast a crisp line on the close wing and a wider penumbra on the slab. The narrow red stripe should retain its colour on either side of the sun–shade boundary.

Work in linear light. Give the sun a finite angular size and use the stated openings, roof or outdoor sky to shape the daylight. Where direct sun is specified, let shadow edges sharpen near their caster and widen with distance. Use restrained contact darkening only at real joins. Match the generated outside world in reflections to the direction and colour of the actual daylight. Lock exposure and white balance for the full loop and orbit, then tone-map once for display.

## Motion, contacts and timing

Over 12 seconds the mechanic moves the control stick left, then right and back to neutral. Couple that motion to opposite aileron deflections, using their individual hinge axes so each surface clears its wing skin. Keep the aircraft and all ground-contact points fixed.

At 0, 3, 6, 9 and 12 s pose the stick at centre, left, centre, right and centre. A smooth sinusoid gives equal entry and exit velocity. Viewed from the pilot's seat, moving the stick left lifts the left aileron and lowers the right. Drive both from one control value and keep the elevators fixed. The mechanic's hand follows the grip while the shoulder stays at the cockpit edge.

Build the moving cutout as a sweep envelope of the aileron plus a small assembly clearance. Inspect a cross-section near the root and tip, since a tapered hinge line can clear at one end and bind at the other.

Build a little working skeleton before dressing the joints. Give every pin a centre, an axis and a parent transform in model units. Evaluate the driving coordinate first, then the dependent links, then hands, sleeves and flexible covers. Use one consistent solution branch at a reversal. Compare fixed lengths at both limits and at two intermediate angles. A link can be the right length in the end poses and still cut through its frame halfway. Size the collision envelope to include the head of a pin, a turned cuff and the thickness of each moving plate.

Use a single deterministic elapsed-time source. Evaluate the action with u = (elapsed modulo 12) / 12. Bind transforms, deformation, material phase and event timing to that value. Evaluate each pose directly or replay a precomputed periodic solution. Pausing or throttling the tab must not introduce integration drift. At the wrap, match both pose and velocity, including child transforms and shader normals. An endpoint reached at nonzero speed continues into the next frame without an extra hold.

## Three frames to design around

- 0 s — neutral. The two coloured wing stripes run across their hinge gaps and the trestle is visibly loaded.
- 3 s — left input. See the near and far trailing edges rotate in opposite senses while the canopy reflection stays fixed.
- 9 s — right input. Each aileron has traded roles and both cutouts still show an open hinge line.

## Camera, cinematic mode and controls

Frame the near tip against the open door during the first orbit quadrant. On the far side let the viewer see the trestle pad, hinge brackets under the wing and the tail skid's separate shadow. Keep rotating about the glider's centre of span.

Start playback immediately in the saved fixed view. Hold the camera perfectly still until a deliberate camera input. **C / Cinematic** starts a slow 360° orbit around the entire miniature, taking exactly 24 seconds, or two 12-second action loops. Use a stable up vector and a camera phase independent of the wrapped action phase. Keep the complete moving envelope in frame. Start the orbit from the current view with smooth easing, and restore the exact saved composition when Cinematic is switched off.

A deliberate drag or scroll enters manual inspection. Orbit about the same subject and clamp zoom before the near plane cuts the foreground. Return to a steady view on release. **Space** pauses or resumes scene and cinematic time together. **R / Reset View** restores time zero, the opening lens, the saved pose and fixed-camera playback. Treat a wall that obscures the back view as a removable cutaway. Fade the obstructing panel while keeping its daylight occlusion stable. Retain the subject geometry, supporting props and their shadows through the fade.

## Rendered checks

**Opening-frame check.** From the fixed shot identify the cream wing, blue repair bench and windsock without zoom. At full resolution trace the red tape from its roll to the matching fabric sample, then use the orbit to see the bags hanging on hooks.

Capture the fixed opening frame with the interface faded, before using zoom or Cinematic. At a 480 × 270 thumbnail, identify the subject and the two supporting shapes named in the check above. At 1280 × 720 verify that at least three specified objects from each of the first five groups can be picked out in that same shot. During the orbit, check all five items in each of the six groups, their contact with the set, and their clearance from the animated subject. If an area reads as bare flooring, a blank wall or a closed box when its furnishings should be visible, re-stage the pieces, open the shelving or improve the daylight, then render and inspect the fixed shot again.

A painted stripe crossing each hinge should break angle when the ailerons deflect and line up again at neutral. Check that the near tip and tail remain in frame and that the open hangar doorway stays bright without clipping the fabric highlights.

Freeze at the two extreme deflections. On each wing trace the stripe up to the gap, through the angle change and back at neutral. From the tail-facing orbit angle look for daylight through each hinge gap and continuous contact at the trestle. Compare the apron edge across those frames to catch camera drift.

You must test the actual rendered HTML in **local headed Chromium**, using browser MCP or Playwright with a visible browser. Open the file directly from disk. Disable network access before reload and watch for page errors, missing resources, shader compile failures and WebGL errors. Wait for a painted frame. Inspect the composition at 1280 × 720 and at a portrait size such as 390 × 844. Verify the original shot stays still while the subject moves, all important shapes fit, and a foreground control never obscures the action after fading.

Inspect the three reference states above and watch a complete 12 s action cycle. Compare fixed-camera renders at 0 and 12 s under identical conditions, then inspect one frame on either side of the seam to catch a repeated frame, velocity jump or flickering surface. A paused test clock may expose exact times to the browser tools. Run **Cinematic** for its full 24 s circuit, inspect the back quarter and check that it passes the starting azimuth once. Exercise pause/resume, a manual inspection, Cinematic exit and Reset View. After the first click, check event logs against the visible actions and make sure a second click does not start a duplicate soundtrack. Correct visible failures and repeat the affected check. Claim only checks actually observed.

## Single-file HTML delivery

Draw everything in code, including reflections, environment, textures, markings, geometry, light and sound. You may use any rendering library or native browser graphics API, with the complete runtime, shaders, styles and dependencies embedded in the delivered HTML. Generate all visual and audio assets at runtime from code. Exclude CDNs, URL imports, network fetches, downloaded fonts and prebuilt images, HDRIs, models or recordings, including base64 copies. Keep procedurally generated detail repeatable with a fixed seed. Render at antialiased display resolution with a full-window canvas. Keep materials continuous on resize and exclude pixelation, dithering filters, watermarks and postprocessing that obscures the miniature.

DO NOT TOUCH OR LOOK AT ANY FILES OUTSIDE THIS WORKSPACE OR IN ANY OTHER DSH WORKSPACES. DO NOT READ OR COPY CODE FROM ANY OTHER WORKSPACES.