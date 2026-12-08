# Boat on the Docks

Create one complete, self-contained HTML file rendering **Boat on the Docks** as a photorealistic, real-time 3D miniature in daylight. Open on the fixed composition described below. Build the entire scene in code. Use the suggested dimensions as modelling targets and keep proportions, material scale and clearances consistent from every angle.

## Furnish the scene

Make the moored boat part of a small working fishing port. Frame its deck between a foreground net loft and a receding line of fish sheds, with a farther harbour arm visible through the opening beside the bow. Fill both sides of the waterline while keeping a clean patch of water for the boat's reflection.

Build all six groups below as part of the miniature. In the fixed opening shot, show the first five in overlapping foreground, middle-distance and background layers. Give each a recognisable silhouette. Use the last group to furnish the reverse side seen during the orbit. Place the dominant subject and the largest piece in each group before adding material effects. Have every group in place on the first fully rendered frame. Keep the named fittings, stock and loose objects physically present when seen from the side. If the build budget gets tight, simplify repeated meshes and instance stock while retaining the different silhouettes and occupied surfaces.

- **Near quay corner.** Place a nesting stack of perforated fish boxes, a two-wheel box barrow, a coil of thick blue landing rope, a cast-iron bollard, and a fish-market tally board on a post. Make the top box partly loaded with slatted dividers. Park the barrow with its nose tucked beneath the stack and give the rope room to sag naturally around the bollard.

- **Working deck.** Include a cork-lined net basket, a pear-shaped net float, a flat wooden mending shuttle, a tub of coiled groundline, and a weathered sorting board over a hatch. Group them around the seated crew member. Let a short piece of repaired mesh drape over the sorting board and keep all five pieces in the boat's moving frame.

- **Net loft and hoist.** Model a shallow loft with open double doors, a beam holding repair netting, a pulley block below the lintel, a bank of pegged float lines, and a low pallet of bundled net weights. Let one length of net hang in silhouette inside the doors. Align the pallet with the existing crane's landing area and keep it off the boat's fender side.

- **Fish sheds behind the crane.** Build two adjoining pitched sheds of different heights, a raised loading sill, a sliding corrugated door on its rail, a row of roof vents, and a ledger desk in the near doorway. Stagger the shed roofs to suggest the rest of the quay. Put a stack of empty fish-box lids against the sill and show depth through the doorway.

- **Harbour arm and distant bank.** Show a short stone breakwater, a low navigation beacon, a pier ladder, three stepped waterfront house fronts, and a slipway running under the same harbour water. Use softer colours and simple roofs at the far bank. The slipway and arm must share the original water object with the fishing boat, with no seam across the intervening harbour.

- **Back edge of the quay.** Include a bait-locker row with vented doors, a hose wheel fixed to a post, a folded landing net on a peg, a cast drain cover, and a bicycle leaning on the loft wall. Connect the hose through a fixed stopcock and lead the drain into the quay masonry. Reveal the backs of the open loft doors and the bicycle on the landside orbit.

**Evidence of use.** Add a stationary dockhand in rolled sleeves at the loft sill reading the box tally. Put one damp box on the barrow and drier stacked ones under the shed eave. Carry the same faded paint stripe across those boxes so the trip from deck to sorting shed reads as one job. Ground any supporting figures or parked equipment at their actual contact points. Keep additional activity within the original closed loop.

## Fixed camera and composition

Look down from just above the wheelhouse of a small inshore fishing boat moored parallel to a stone quay. Frame the vessel on a diagonal, bow in open water at lower left, stern under a yellow dock crane at upper right. Leave the near gunwale low enough to see the working deck and a crew member mending a net.

Use an orthographic lens approximately 30° above the water. Keep the full hull inside the outline of the harbour slice and leave open water in front of the bow. Give the terrain or street slice a readable cut edge. Preserve a narrow border outside the populated site. Compose for 16:9 and preserve the full shot when the window is resized.

Use a roughly 9 m working boat against a raised quay. Give the bow open space and set the crane base back from the stern. Moor through fore and aft fairleads to fixed bollards. A ladder down the quay, a pale band at high water and a lower darker masonry course should establish the relative heights without labels. Keep the net-mender visible over the gunwale.

Keep parallel edges parallel. Fit the orthographic vertical span from the projected bounds of the complete slice at the specified elevation. Save the resulting span, target and camera quaternion as the reset pose. Compose the full 16:9 picture first. On a narrow screen reserve the missing aspect space outside the populated 16:9 composition. Keep the same sightline, contact points and cut edges visible.

Fit the populated footprint close to the opening frame, roughly 82–90% of its limiting dimension at 16:9, with a narrow border outside the set. Hold the prescribed camera angle and the subject’s apparent size. Bring adjacent scenery inward, step down tall foreground props, or place the next bay through a real opening if all the stock initially forces a wider lens. Reserve clear space for the specified action, sightline and paths. Group the perimeter stock at multiple heights. Shape the ground in steps and connect the foreground to its wider setting with the named path, structure or terrain. Let distant forms overlap while keeping a gap behind the main moving silhouette. Use daylight and smaller object scale to keep the far layer subordinate. Use instanced meshes and varied profiles for repeated stock while preserving the six distinct groups.

## Geometry, supports and surroundings

Loft the hull through unequal ribs with a flared bow and a flatter stern. Add rounded rubbing strakes, netting with weighted edges, a spool with distinct cheeks, two compressed tyre fenders and mooring lines led through real fairleads. Break the painted hull finish at the waterline and where crates would rub it.

Use a clipped planar reflection or a reflected procedural scene for the quay, cabin and fenders. Distort the reflection coordinates from the same wave gradients that supply the surface normals. Keep all visible liquid in one fixed, connected mesh or volume. Put surface effects on that object and keep its boundary sealed against the enclosing geometry, with zero visible gaps at the edges or across the water itself.

Fit the two tyre fenders to attachment points and compress their profiles between stone and hull. Use separate port and starboard rail curves traced from the lofted hull. Close the deck at the bulwarks, fit a hatch coaming and run scuppers outboard. Position the seated crew member and net in the boat's frame so they ride the same roll.

## Materials and surface detail

Peel hull paint along the rub rail, keep rust streaks under fittings and reserve darker rough rope fibres for the shaded underside of the lines. Vary masonry joints along the quay. Model the largest net cells and weights near the hands, then fade fine twine into a filtered pattern on the working deck.

Keep separate the colour transmitted through the water, what the surface reflects and the light that is blocked by nearby scenery. Use a fixed coordinate frame for the large-scale water shape. Estimate local depth from the actual submerged support geometry. Increase absorption with path length, blend reflections with the viewing angle and keep the reflected horizon consistent with the main shot. Check a shallow or obstructed patch alongside open water to verify that the surface still meets objects through full wave displacement and that a reflection can be interrupted by real geometry. For the air-to-water interface, an index near 1.33 gives roughly 2% reflection head-on and a much stronger sky reflection near grazing incidence. Let this angle response and local depth determine the final balance.

## Water and its boundaries

Use one fixed harbour-water object beneath the quay, fenders and boat footprint. Give it enough overlap to survive the troughs. Use the opaque hull and its actual waterline to mask water inside the boat. Distort the reflection from the surface slope at the same sample used for shading, then occlude it with current hull and quay geometry. Follow the near gunwale in the reflection at crest and trough. No line of background should show at either contact.

## Daylight and reflections

At 9 a.m. the sun catches the wheelhouse roof from the quay side. Let the cabin windows reflect a broad sky shape while still revealing the seat. Use green-blue reflected light beneath the hull overhang. Keep the map of damp patches fixed in the timber grain.

Reflect the real cabin, crane and fenders in the water. A railing may leave the screen during the orbit and still belong in its reflection. Keep the sun glint narrow on small slopes and carry a little green bounce onto the hull under the rubbing strake.

Work in linear light. Give the sun a finite angular size and use the stated openings, roof or outdoor sky to shape the daylight. Where direct sun is specified, let shadow edges sharpen near their caster and widen with distance. Use restrained contact darkening only at real joins. Match the generated outside world in reflections to the direction and colour of the actual daylight. Lock exposure and white balance for the full loop and orbit, then tone-map once for display.

## Motion, contacts and timing

Use one fixed, connected harbour surface extending beneath the quay and through the hull footprint. Animate two low periodic swells over 12 seconds. Sample that same height field at bow, stern and beam to derive heave, pitch and roll. Keep the quay fastenings fixed and recalculate slack line curves to the moving cleats.

For the 12 s sea state combine waves with periods of 12 and 6 s and different directions. Use average bow/stern/beam samples for heave and finite differences over the actual sample spacing for pitch and roll. Start with centimetres of displacement. Recompute fender and rope endpoints after applying the hull transform. Adjust swell until both side lines retain slack and hull plating clears stone.

Give the seated crew member one small 12 s mending gesture. Pin one knot to the holding hand, pass a short loop through it with the other, then return both hands to the first pose. Evaluate these contacts in deck space before applying boat motion.

Evaluate the water under the hull's fore, aft, port and starboard sample points in the same world coordinate system used by the surface shader. Fit a local water plane or compute pitch and roll from those height differences and known baselines. Apply heave and small rotations around a point near the waterline. Re-evaluate moving rope ends in the new pose and solve a slack curve to the stone-side bollards. Bound the full hull and wheelhouse movement against the quay face, ladder and crane as well as the two tyre fenders.

Use a single deterministic elapsed-time source. Evaluate the action with u = (elapsed modulo 12) / 12. Bind transforms, deformation, material phase and event timing to that value. Evaluate each pose directly or replay a precomputed periodic solution. Pausing or throttling the tab must not introduce integration drift. At the wrap, match both pose and velocity, including child transforms and shader normals. An endpoint reached at nonzero speed continues into the next frame without an extra hold.

## Three frames to design around

- 0 s — show water beneath the bow, a small sag in each line and both moorings attached to fairleads.
- Near a crest — reveal the darker hull paint momentarily submerged and the near fender compressed against the quay.
- Near a trough — recover part of the waterline stripe while the mooring still has slack at the fixed bollard.

## Camera, cinematic mode and controls

The seaward orbit should separate the fenders in silhouette. On the quay side keep the camera above the crane base and outside the jib, exposing the line attachments and a view down into the cockpit. The horizon and masonry remain level as the boat rolls.

Start playback immediately in the saved fixed view. Hold the camera perfectly still until a deliberate camera input. **C / Cinematic** starts a slow 360° orbit around the entire miniature, taking exactly 24 seconds, or two 12-second action loops. Use a stable up vector and a camera phase independent of the wrapped action phase. Keep the complete moving envelope in frame. Start the orbit from the current view with smooth easing, and restore the exact saved composition when Cinematic is switched off.

A deliberate drag or scroll enters manual inspection. Orbit about the same subject and clamp zoom before the near plane cuts the foreground. Return to a steady view on release. **Space** pauses or resumes scene and cinematic time together. **R / Reset View** restores time zero, the opening lens, the saved pose and fixed-camera playback. Place the orbit outside the full terrain footprint, with a small elevation change if a foreground structure would otherwise hide the subject for an entire quadrant. Keep physical occlusion for ordinary passes behind posts or scenery. Anchor the horizon to the world.

Put small **CINEMATIC** and **RESET VIEW** controls in the lower right, with keyboard equivalents and a discreet “Click for sound” hint. Fade the controls after about ten seconds of inactivity and wake them on pointer movement or keyboard focus. Keep the title in the browser tab and the picture clear of captions. Let only actual buttons consume pointer events.

## Original sound

Use an original unhurried melody over water laps and a muffled dock ambience. Put one rubber fender squeak near maximum compression and a low rope creak on increasing tension. Synthesize the cues from the shared swell phase and keep the moored engine quiet.

Generate the score, ambience and effects with Web Audio oscillators, filtered seeded noise and shaped gain envelopes. Start or resume the AudioContext on the first click or tap and join the current scene phase. Place local action cues at the part making the sound and use the rendered camera orientation for stereo position. Fit the complete musical phrase into the 12 s action loop using whole bars. Repeat that score twice during each cinematic circuit. Crossfade noise beds at their boundary. Pause or reset the audio transport with the scene, allow a short gain ramp to prevent clicks, and do not create a second set of voices after a reset. Log sound activation and timestamped action cues once per actual event, never once per animation frame.

## Rendered checks

**Opening-frame check.** In the opening still identify the boat, hanging repair net and stepped shed roofs. At full size trace the landing route from deck to crane to box barrow. On the landside orbit check that the breakwater's reflection joins the same water under the bow.

Capture the fixed opening frame with the interface faded, before using zoom or Cinematic. At a 480 × 270 thumbnail, identify the subject and the two supporting shapes named in the check above. At 1280 × 720 verify that at least three specified objects from each of the first five groups can be picked out in that same shot. During the orbit, check all five items in each of the six groups, their contact with the set, and their clearance from the animated subject. If an area reads as bare flooring, a blank wall or a closed box when its furnishings should be visible, re-stage the pieces, open the shelving or improve the daylight, then render and inspect the fixed shot again.

At the lowest trough the near fender should still sit between hull and stone. At the highest crest the water must meet the hull continuously. A bright reflection from the cabin should break up in the swell while a stripe painted on the cabin stays sharp.

Freeze at maximum roll toward the quay and maximum roll away. Check uninterrupted water against the bow, line exits through both fairleads and the compressed tyre profiles. Look beneath the bow-quarter silhouette for reflected cabin colour. Follow the seated person's hips and net weights to confirm they ride the deck without sliding.

You must test the actual rendered HTML in **local headed Chromium**, using browser MCP or Playwright with a visible browser. Open the file directly from disk. Disable network access before reload and watch for page errors, missing resources, shader compile failures and WebGL errors. Wait for a painted frame. Inspect the composition at 1280 × 720 and at a portrait size such as 390 × 844. Verify the original shot stays still while the subject moves, all important shapes fit, and a foreground control never obscures the action after fading.

Inspect the three reference states above and watch a complete 12 s action cycle. Compare fixed-camera renders at 0 and 12 s under identical conditions, then inspect one frame on either side of the seam to catch a repeated frame, velocity jump or flickering surface. A paused test clock may expose exact times to the browser tools. Run **Cinematic** for its full 24 s circuit, inspect the back quarter and check that it passes the starting azimuth once. Exercise pause/resume, a manual inspection, Cinematic exit and Reset View. After the first click, check event logs against the visible actions and make sure a second click does not start a duplicate soundtrack. Correct visible failures and repeat the affected check. Claim only checks actually observed.

## Single-file HTML delivery

Draw everything in code, including reflections, environment, textures, markings, geometry, light and sound. You may use any rendering library or native browser graphics API, with the complete runtime, shaders, styles and dependencies embedded in the delivered HTML. Generate all visual and audio assets at runtime from code. Exclude CDNs, URL imports, network fetches, downloaded fonts and prebuilt images, HDRIs, models or recordings, including base64 copies. Keep procedurally generated detail repeatable with a fixed seed. Render at antialiased display resolution with a full-window canvas. Keep materials continuous on resize and exclude pixelation, dithering filters, watermarks and postprocessing that obscures the miniature.

Deliver only the complete, offline HTML source beginning with `<!doctype html>` and ending with `</html>`, with zero startup console errors.
