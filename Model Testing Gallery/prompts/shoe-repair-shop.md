# Shoe Repair Shop

Create one complete, self-contained HTML file rendering **Shoe Repair Shop** as a photorealistic, real-time 3D miniature in daylight. Open on the fixed composition described below. Build the entire scene in code. Use the suggested dimensions as modelling targets and keep proportions, material scale and clearances consistent from every angle.

## Furnish the scene

Make the shop a sequence from customers' worn shoes at the entrance to finished pairs at the pickup shelf. The working boot sits between a heavy stitching machine and tall racks of wooden lasts. Leave the lower buffing quadrant as a clear window through all that equipment.

Build all six groups below as part of the miniature. In the fixed opening shot, show the first five in overlapping foreground, middle-distance and background layers. Give each a recognisable silhouette. Use the last group to furnish the reverse side seen during the orbit. Place the dominant subject and the largest piece in each group before adding material effects. Have every group in place on the first fully rendered frame. Keep the named fittings, stock and loose objects physically present when seen from the side. If the build budget gets tight, simplify repeated meshes and instance stock while retaining the different silhouettes and occupied surfaces.

- **Customer drop-off.** Place a shallow counter of tagged shoes, a folding boot jack, a low footstool, a rack of folded repair tickets, and a metal bell with a thumb button. Pair two shoes with matching string tags and leave one single boot awaiting its partner. Place the bell on the customer side, well away from the rotating spindle.
- **Cobbler's station.** Include a jar of edge dressing with its lid on, a shaped wooden boot tree, a brush with horsehair bristles, a whetstone in a box, and a rack of heel lifts stacked by thickness. Keep these along the back lip of the counter. Seat the boot tree in a spare upper so the viewer can see why it has that shape.
- **Stitching corner.** Model a cast post-bed stitcher, a shallow spool stand, a row of narrow awls, a folded strip of stitched welt, and a creased leather apron on a hook. Put a strip of welt on the stationary stitcher's small platform and split the pale spool silhouette from the black casting behind it.
- **Material wall.** Build a pigeonhole rack of wooden lasts, rolled pieces of tan hide, sheets of black sole rubber, a bank of labelled tack drawers, and a rod holding pre-cut insoles. Alternate last sizes and point pairs heel-out and toe-out within adjacent bays. Show the roll edges of hide and the square edges of rubber below.
- **Shop window.** Show a tiered pickup shelf of polished pairs, a price list in a timber frame, a small original shoe-repair emblem in relief, a striped fabric awning, and a pavement bin with a slotted top. Give the finished footwear tighter window reflections than the tagged drop-offs. Keep the window display visible from the opening and through the front from outside.
- **Behind the finisher.** Include a ducted dust collector, a removable cloth dust bag, a rack of spare buffing wheels, a steel brush guard on a shelf, and a short wall-mounted power trunk. Connect the collector to the fixed housing with a ribbed duct. The orbit should expose that connection and the separation between the hub and the working boot.

**Evidence of use.** Hang one pickup envelope with the same punched number as a tag on the parked partner boot. Leave a neat row of removed heel lifts in the material bin and a small print in the dust where a finished pair has been picked up. Keep the active toe and cloth wheel cleanly in view. Ground any supporting figures or parked equipment at their actual contact points. Keep additional activity within the original closed loop.

## Fixed camera and composition

Show a cobbler at a polishing spindle inside an open-front street workshop. Frame the face of the wheel in three-quarter view, with a black leather boot in hand and its scuffed partner on the counter. A shoe last, stitcher and shallow row of labelled drawers fill the rear wall.

Use a 28° elevated view with mild perspective. Leave the near boot, wheel rim and far boot on three separate sightlines. Frame the cutaway as one complete miniature. Give exposed floors and walls thickness. Keep the narrow surround outside the built scene. Compose for 16:9 and preserve the full shot when the window is resized.

Set the finisher near the open front of the shop, with a low stool just outside the guard and a bench for the matching boot. Position the heel of the spare boot on a rubber mat and a shoe last farther back. Leave open space under the exposed lower wheel quadrant so the hands can present the toe without crossing the hub.

Use mild perspective, roughly 30–35° vertical field of view, at the specified elevated angle. Frame by moving the camera along its line to the target, then save its target, orientation, distance and lens. Compose the full 16:9 picture first. On a narrow screen reserve the missing aspect space outside the populated 16:9 composition. Keep the same sightline, contact points and cut edges visible.

Fit the populated footprint close to the opening frame, roughly 82–90% of its limiting dimension at 16:9, with a narrow border outside the set. Hold the prescribed camera angle and the subject’s apparent size. Bring adjacent scenery inward, step down tall foreground props, or place the next bay through a real opening if all the stock initially forces a wider lens. Reserve clear space for the specified action, sightline and paths. Group the perimeter stock at multiple heights. Give storage racks side panels, intermediate shelves and occupied lower levels. Keep daylight strong enough to distinguish their contents. Use instanced meshes and varied profiles for repeated stock while preserving the six distinct groups.

## Geometry, supports and surroundings

Make the boots from a shaped vamp, stitched quarters, a layered sole and a block heel. Build the finisher with a flanged shaft, stitched buffing discs, an open wheel guard and a dust tray. Vary the leather finish so the toe takes a tighter reflection than the creases behind it.

Align the wheel's procedural cloth grain with its circular stitch lines. Use a local compression mask centred on the real boot-to-wheel contact point.

Make the wheel from several stacked fabric discs held between flanges on a common shaft. The fixed guard wraps the upper section, leaving the working lower quadrant visible. Give each boot a separate sole welt, toe cap and small opening around the tongue. Put the seated cobbler's feet on the floor and support the spare boot fully at heel and sole.

## Materials and surface detail

Use radial stitched channels on the buffing wheel and local fraying on its edge. Tighten the leather reflection on the polished toe and roughen it over the creases. Render the compressed circle of working fibres slightly darker and shorter at real contact. Keep the companion boot's toe highlight a useful stationary comparison.

Generate fine detail in the material's manufacturing direction. A cloth, furrow, fibre or timber grain follows the local cut, weave or fold, including across a curved edge. Where a strand affects the foreground silhouette, give it geometry or a stable coverage treatment. Inside a distant surface use filtered directional colour and roughness. Fade these representations together over projected feature width and preserve average brightness through the transition. Inspect moving shadows as well as lit detail to catch a high-frequency pattern that still flickers in a downsampled shadow map. Measure the widest nearby strand or weave repeat against its expected screen width. Fade individual coverage smoothly as the feature approaches one pixel and preserve its contribution to the averaged material.

## Daylight and reflections

Use low midmorning sun entering under the shop awning. Let the pavement supply a large soft fill under the counter. Render the black leather with visible tonal variation and the wheel cloth with short directional fibres. A narrow highlight from the street should describe the curve of both toes.

Put the shopfront light across both toes from the same direction. Let the left edge of the wheel throw a soft, moving contact shadow just before the toe reaches it. Return broad pavement light into the dark space between guard and dust tray.

Work in linear light. Give the sun a finite angular size and use the stated openings, roof or outdoor sky to shape the daylight. Where direct sun is specified, let shadow edges sharpen near their caster and widen with distance. Use restrained contact darkening only at real joins. Match the generated outside world in reflections to the direction and colour of the actual daylight. Lock exposure and white balance for the full loop and orbit, then tone-map once for display.

## Motion, contacts and timing

Over 10 seconds the cobbler brings the boot gently against the exposed lower quadrant of the rotating cloth wheel, holds it, then withdraws. Deform the disc fibres locally at contact. Keep both hands behind the boot and keep the toes of the seated figure planted.

Choose a visually readable constant spindle rate with an integer turn count in 10 s. Bring the toe in once, hold briefly, then withdraw along the same accessible lower quadrant. Locate the compression from closest point on the wheel in world space and express it in the spinning wheel's local frame. The patch must stay under the boot while fresh fibres rotate through it.

Determine clearance using the widest part of the leather toe and sample its outer vertices. Test the wheel flange and guard against that swept shape before allowing any fibre deformation at the exposed contact patch.

Set up a contact target on each interacting surface and a second reference point a short distance behind it, so both orientation and position can be recovered. Define clear approach, contact, hold and separation intervals in the loop. During contact, transfer motion to the supported object or compliant surface through that target. Keep a small visible gap where no pressure is applied. Use the same contact state to drive the shadow, deformation and any sound event. Check the full extremities of hands and held props on either side of the working position.

Use a single deterministic elapsed-time source. Evaluate the action with u = (elapsed modulo 10) / 10. Bind transforms, deformation, material phase and event timing to that value. Evaluate each pose directly or replay a precomputed periodic solution. Pausing or throttling the tab must not introduce integration drift. At the wrap, match both pose and velocity, including child transforms and shader normals. An endpoint reached at nonzero speed continues into the next frame without an extra hold.

## Three frames to design around

- 0 s — the boot toe is separated from the spinning cloth and the parked boot remains sunlit.
- 5 s — hold one contact on the lower quadrant with local compression and a friction sound.
- 10 s — the toe has withdrawn and the wheel is still turning freely.

## Camera, cinematic mode and controls

Round the machine to expose the stationary guard brackets and shaft end. From the open side be sure the operator's two hands stay behind the boot and the toe-to-cloth contact remains visible. Keep the parked partner in frame for a direct material comparison.

A deliberate drag or scroll enters manual inspection. Orbit about the same subject and clamp zoom before the near plane cuts the foreground. Return to a steady view on release. **Space** pauses or resumes scene and cinematic time together. **R / Reset View** restores time zero, the opening lens, the saved pose and fixed-camera playback. Treat a wall that obscures the back view as a removable cutaway. Fade the obstructing panel while keeping its daylight occlusion stable. Retain the subject geometry, supporting props and their shadows through the fade.

## Rendered checks

**Opening-frame check.** At opening size identify the stitcher, last wall and pickup shelf around the cobbler. At full size compare a tagged scuffed sole to a finished pair. The toe should still visibly contact only the cloth fibres at the lower quadrant.

Capture the fixed opening frame with the interface faded, before using zoom or Cinematic. At a 480 × 270 thumbnail, identify the subject and the two supporting shapes named in the check above. At 1280 × 720 verify that at least three specified objects from each of the first five groups can be picked out in that same shot. During the orbit, check all five items in each of the six groups, their contact with the set, and their clearance from the animated subject. If an area reads as bare flooring, a blank wall or a closed box when its furnishings should be visible, re-stage the pieces, open the shelving or improve the daylight, then render and inspect the fixed shot again.

The moving toe should meet the cloth just once per cycle. It must remain clear of the metal hub and guard. The bright highlight should travel around the toe with its orientation, while the companion boot's highlight stays in place.

At the centre of the hold check the boot touches cloth yet clears hub, flange and guard. Scrub a few frames and confirm the compression follows the contact point rather than spinning away with a patch of wheel. Compare the two toe highlights during the approach and after full withdrawal.

You must test the actual rendered HTML in **local headed Chromium**, using browser MCP or Playwright with a visible browser. Open the file directly from disk. Disable network access before reload and watch for page errors, missing resources, shader compile failures and WebGL errors. Wait for a painted frame. Inspect the composition at 1280 × 720 and at a portrait size such as 390 × 844. Verify the original shot stays still while the subject moves, all important shapes fit, and a foreground control never obscures the action after fading.

Inspect the three reference states above and watch a complete 10 s action cycle. Compare fixed-camera renders at 0 and 10 s under identical conditions, then inspect one frame on either side of the seam to catch a repeated frame, velocity jump or flickering surface. A paused test clock may expose exact times to the browser tools. Run **Cinematic** for its full 20 s circuit, inspect the back quarter and check that it passes the starting azimuth once. Exercise pause/resume, a manual inspection, Cinematic exit and Reset View. After the first click, check event logs against the visible actions and make sure a second click does not start a duplicate soundtrack. Correct visible failures and repeat the affected check. Claim only checks actually observed.

## Single-file HTML delivery

Draw everything in code, including reflections, environment, textures, markings, geometry, light and sound. You may use any rendering library or native browser graphics API, with the complete runtime, shaders, styles and dependencies embedded in the delivered HTML. Generate all visual and audio assets at runtime from code. Exclude CDNs, URL imports, network fetches, downloaded fonts and prebuilt images, HDRIs, models or recordings, including base64 copies. Keep procedurally generated detail repeatable with a fixed seed. Render at antialiased display resolution with a full-window canvas. Keep materials continuous on resize and exclude pixelation, dithering filters, watermarks and postprocessing that obscures the miniature.

Deliver only the complete, offline HTML source beginning with `<!doctype html>` and ending with `</html>`, with zero startup console errors.

DO NOT TOUCH OR LOOK AT ANY FILES OUTSIDE THIS WORKSPACE OR IN ANY OTHER DSH WORKSPACES. DO NOT READ OR COPY CODE FROM ANY OTHER WORKSPACES.