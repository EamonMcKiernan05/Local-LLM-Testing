# Bus Shelter

Create one complete, self-contained HTML file rendering **Bus Shelter** as a photorealistic, real-time 3D miniature in daylight. Open on the fixed composition described below. Build the entire scene in code. Use the suggested dimensions as modelling targets and keep proportions, material scale and clearances consistent from every angle.

## Fixed camera and composition

Build a roadside slice with a glass bus shelter, one passenger and a folded pushchair. Look diagonally through the missing near end so the roof, bench and kerb read as a single small structure. Place the passenger behind the glass return and leave a bright strip of pavement visible in front.

Use a 27° elevated orthographic view from slightly ahead of the shelter. Let one corner of the roof project beyond the bench while the passenger's face remains visible. Give the terrain or street slice a readable edge and leave breathing room around its silhouette. Compose for 16:9 and preserve the full shot when the window is resized.

Set a 3.5 m shelter beside a single raised kerb with a narrow verge at one end. Show the pavement slope down to the road and the four post bases actually meeting it. Tuck the folded pushchair beside the passenger, leaving the boarding strip clear. Build shallow frontages across the road so the houses reflected in the glazing belong to this piece of street.

Keep parallel edges parallel. Fit the orthographic vertical span from the projected bounds of the complete slice at the specified elevation. Save the resulting span, target and camera quaternion as the reset pose. Compose the full 16:9 picture first. On a narrow screen extend the quiet surround or reserve the missing aspect space. Keep the same sightline, contact points and cut edges visible.

## Geometry, supports and surroundings

Model slim aluminium posts, rubber glazing channels, a perforated metal seat, a timetable case and a bolted footplate at each post. Build the pushchair wheels and folded fabric as separate forms. Generate small finger smudges only where hands would touch the glass and leave most of each pane clear.

Render the panes in a stable depth order or use order-independent transmission. Avoid coincident glass faces where the end and back panels meet.

Keep the roof cap, back sheet and overlapping end return as distinct assemblies. Make the rear mullions deep enough to house the edge channels. Fold the passenger's coat over the seat edge. Pin the timetable's straight edge to the grip and give the page a true fold with a separately curving corner.

## Materials and surface detail

Put green attenuation mainly into thick glass edges. Vary the pavement slabs by grit size and joint wear, and leave the seat perforations open wherever they break its silhouette. Generate tiny columns of printed marks that bend with the timetable in the paper's own coordinates.

Make each visible pane a bounded optical surface with an identifiable edge and a physical seat. Resolve the opaque room first, then the transmitted scene and exterior reflection. Count glass thickness once at a shared boundary. Use view-angle reflectance, with modest face-on reflections and stronger ones near grazing angles. Keep opaque mullions and near objects in front of transmitted content. During the side orbit, fall back to an offscreen rendering of the procedural room or analytic scene intersection if a reflected object leaves the screen. Avoid black borders at the viewport edge. A useful starting glass index is about 1.5. Keep clean, face-on panes close to smooth and broaden only the dirty or deliberately frosted regions. Thickness belongs in the scene's length units.

## Daylight and reflections

Set it just past noon. Sun passing through the shelter lays a roof-shaped shadow onto the kerb. Use faint green on the edges of the glass and a soft, angle-dependent reflection of a simple row of houses generated across the road. Keep the passenger visible through both.

Use the front edge of the roof to locate the noon shadow on the kerb. Let a few seat perforations admit light near the bench but soften those spots on the more distant paving. Reflected façades grow stronger toward grazing angles and remain stable as the paper moves behind the glass.

Work in linear light. Give the sun a finite angular size and use the stated openings, roof or outdoor sky to shape the daylight. Where direct sun is specified, let shadow edges sharpen near their caster and widen with distance. Use restrained contact darkening only at real joins. Match the generated outside world in reflections to the direction and colour of the actual daylight. Lock exposure and white balance for the full loop and orbit, then tone-map once for display.

## Motion, contacts and timing

The passenger stays seated, holding a folded paper timetable in one hand. Over eight seconds a breeze lifts its free corner, bows the sheet and lets it settle. Pin the fold and the fingertips, compute continuous normals along the curl, and keep it clear of the passenger's coat.

Over 8 s, bend the free corner up by roughly 2–3 cm, twist it slightly and let it settle with a small lag along the edge. Weight displacement by distance from the fold and zero it at each finger contact. Use one closed phase for shape and shadow. The passenger's trunk, pushchair and shelter stay planted.

Put the paper's ink and fibre normals in material coordinates. Evaluate the curled page's tangent frame after bending, so the print foreshortens around the fold and its specular edge travels with the paper.

Construct the deforming item in its rest configuration, tag its attachment region and let deformation decay smoothly to zero there. Sample the remaining shape from a closed, deterministic phase. Preserve approximate length along the surface even when the projected shape shortens. Recompute tangents or surface normals after bending so the highlights and cast shadow describe the same shape as the silhouette. Give the nearest obstacles simple collision surfaces in the same space. Check the moving edge halfway between the obvious end poses, where maximum bowing can occur.

Use a single deterministic elapsed-time source. Evaluate the action with u = (elapsed modulo 8) / 8. Bind transforms, deformation, material phase and event timing to that value. Evaluate each pose directly or replay a precomputed periodic solution. Pausing or throttling the tab must not introduce integration drift. At the wrap, match both pose and velocity, including child transforms and shader normals. An endpoint reached at nonzero speed continues into the next frame without an extra hold.

## Three frames to design around

- 0 s — the timetable rests against the knee, with only the fold raised near the fingers.
- 4 s — the corner catches the breeze and its little triangular shadow separates from the folded edge.
- 8 s — the page settles and both the cropped house reflection and fixed shelter post return unchanged.

## Camera, cinematic mode and controls

As the orbit crosses the closed end, let the back and end glazing show the real depth between the bench and the road. On the open side make the paper silhouette legible against the knee. Keep the camera clear of the projecting roof and all posts.

Start playback immediately in the saved fixed view. Hold the camera perfectly still until a deliberate camera input. **C / Cinematic** starts a slow 360° orbit around the entire miniature, taking exactly 16 seconds, or two 8-second action loops. Use a stable up vector and a camera phase independent of the wrapped action phase. Keep the complete moving envelope in frame. Start the orbit from the current view with smooth easing, and restore the exact saved composition when Cinematic is switched off.

A deliberate drag or scroll enters manual inspection. Orbit about the same subject and clamp zoom before the near plane cuts the foreground. Return to a steady view on release. **Space** pauses or resumes scene and cinematic time together. **R / Reset View** restores time zero, the opening lens, the saved pose and fixed-camera playback. Place the orbit outside the full terrain footprint, with a small elevation change if a foreground structure would otherwise hide the subject for an entire quadrant. Keep physical occlusion for ordinary passes behind posts or scenery. Anchor the horizon to the world.

Put small **CINEMATIC** and **RESET VIEW** controls in the lower right, with keyboard equivalents and a discreet “Click for sound” hint. Fade the controls after about ten seconds of inactivity and wake them on pointer movement or keyboard focus. Keep the title in the browser tab and the picture clear of captions. Let only actual buttons consume pointer events.

## Original sound

Use soft electric-piano tones under a distant road wash. Synthesize one brief dry paper flutter on the rising and falling corner, with a little high-frequency damping under the roof. Keep the other street furniture quiet and avoid adding a passing vehicle to explain the sound.

Generate the score, ambience and effects with Web Audio oscillators, filtered seeded noise and shaped gain envelopes. Start or resume the AudioContext on the first click or tap and join the current scene phase. Place local action cues at the part making the sound and use the rendered camera orientation for stereo position. Fit the complete musical phrase into the 8 s action loop using whole bars. Repeat that score twice during each cinematic circuit. Crossfade noise beds at their boundary. Pause or reset the audio transport with the scene, allow a short gain ramp to prevent clicks, and do not create a second set of voices after a reset. Log sound activation and timestamped action cues once per actual event, never once per animation frame.

## Rendered checks

The paper corner should briefly cast a moving triangular shadow on the knee. A post seen through two panes should remain a single straight post, with no doubled silhouettes or dark sorting bands in the glazing.

Pause at peak lift and check for a triangular shadow separated from the fold. Inspect a paving joint through the double-pane corner and a section seen through air. The joint should remain at the same height. Reset and verify the paper settles on the knee without reaching into the coat.

You must test the actual rendered HTML in **local headed Chromium**, using browser MCP or Playwright with a visible browser. Open the file directly from disk. Disable network access before reload and watch for page errors, missing resources, shader compile failures and WebGL errors. Wait for a painted frame. Inspect the composition at 1280 × 720 and at a portrait size such as 390 × 844. Verify the original shot stays still while the subject moves, all important shapes fit, and a foreground control never obscures the action after fading.

Inspect the three reference states above and watch a complete 8 s action cycle. Compare fixed-camera renders at 0 and 8 s under identical conditions, then inspect one frame on either side of the seam to catch a repeated frame, velocity jump or flickering surface. A paused test clock may expose exact times to the browser tools. Run **Cinematic** for its full 16 s circuit, inspect the back quarter and check that it passes the starting azimuth once. Exercise pause/resume, a manual inspection, Cinematic exit and Reset View. After the first click, check event logs against the visible actions and make sure a second click does not start a duplicate soundtrack. Correct visible failures and repeat the affected check. Claim only checks actually observed.

## Single-file HTML delivery

Draw everything in code, including reflections, environment, textures, markings, geometry, light and sound. You may use any rendering library or native browser graphics API, with the complete runtime, shaders, styles and dependencies embedded in the delivered HTML. Generate all visual and audio assets at runtime from code. Exclude CDNs, URL imports, network fetches, downloaded fonts and prebuilt images, HDRIs, models or recordings, including base64 copies. Keep procedurally generated detail repeatable with a fixed seed. Render at antialiased display resolution with a full-window canvas. Keep materials continuous on resize and exclude pixelation, dithering filters, watermarks and postprocessing that obscures the miniature.

Deliver only the complete, offline HTML source beginning with `<!doctype html>` and ending with `</html>`, with zero startup console errors.