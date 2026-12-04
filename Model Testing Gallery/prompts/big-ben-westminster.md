# Big Ben

Create one complete, self-contained HTML file that opens directly in a browser and renders this animated, isometric 3D landmark diorama.

## The opening view

Build a piece of Westminster where Elizabeth Tower, the clock tower commonly called Big Ben, meets the north end of the Palace of Westminster. Open from above the Thames near Westminster Bridge so two clock faces, the tower's junction with the palace and part of the bridge appear together. Keep the tower tallest by a clear margin.

Give the site a rounded rectangular display base with a thin local surface layer, an exposed earth or stone band and a darker foundation. Set it on a warm off-white studio floor with a soft contact shadow. Use clean architectural profiles and gently faceted landscape forms. Render at display resolution with antialiased edges and no pixelation filter. Light it like a real scale model.

## Build the site

Construct a square tower with recessed vertical panels, a clock stage, a belfry and a steep, many-sided roof with gilt detail. Generate the four circular dials once from radial divisions, Roman numerals, translucent pale panels and two hands, then orient a copy to each outward normal. All four should show the same 10:10 from outside and their numerals should read forwards.

Extend a short section of Gothic river frontage beside the tower. End the bridge in real road approaches at both cropped edges and put miniature double-decker buses in a small queue on the roadway. Model the arched green ironwork, stone piers, embankment steps and a few bollards at the water's edge.

## Light and movement

Send mild morning sun across the river frontage, with cool sky fill under the bridge. Keep the warm limestone, dark blue clock detailing and pale dial faces distinct. Use one fixed, connected Thames surface tucked under both banks, every pier and the extent of the modelled river. Perturb the bridge reflection using the water normals.

A small sightseeing launch describes a 48-second closed oval in the broad reach of water beside the bridge. Give it real turning room, keep it outside the pier footprint and compute its wake as a fading pattern on the same river mesh. The clocks hold their set time for the display.

## Camera and controls

Start the **Cinematic / Auto Orbit** at the opening angle. Use an orthographic camera about 35° above horizontal, with the entire base and highest point inside the frame throughout one smooth 96-second circuit. Keep the horizon level and the sun anchored to the site. Adapt the framing to the viewport without clipping a corner.

Add compact controls for **↶ 90°**, **90° ↷**, **Auto Orbit** and **Snap 90°**. Snap relative to the opening bearing. Allow drag to orbit and wheel or pinch to zoom. A manual turn or switching off Auto Orbit holds the chosen shot until the orbit resumes. Put the landmark name in one corner and a **Local Light** control in the other. Start in the daylight described above and allow manual Dawn, Midday, Golden Hour and Night presets. **Space** pauses playback, **R** resets and **H** hides the interface.

## Visual check and output

At the opening angle, the two visible minute hands should agree. As the camera turns, the arches must reveal uninterrupted water beneath them and the boat's reflected hull must follow its curve without touching the quay.

Use a single deterministic 96-second clock. Match position, pose, velocity, camera heading and shader phase across the loop. Check the swept paths of moving people, animals and vehicles against the scenery and each other. Render all visible water as one fixed, connected object. Seal its contact with land or coping, keep displacement and foam on its surface, and check for visible gaps through a full orbit.

Use native WebGL or any rendering library embedded in full. Generate every model, texture, sky, reflection environment and figure in code. Inline all scripts, shaders and CSS. The file must run offline with zero network requests, external assets or build steps. Return only the finished HTML source, from `<!doctype html>` through `</html>`.