# Great Wall of China

Create one complete, self-contained HTML file that opens directly in a browser and renders this animated, isometric 3D landmark diorama.

## The opening view

Build the Mutianyu section of the Great Wall on a long, forested Beijing ridge. Frame an S-shaped run between three masonry watchtowers. Start from one side of the ridge so the near wall crosses the lower third of the frame, rises toward the middle tower and turns away along the high ground.

Give the site a rounded rectangular display base with a thin local surface layer, an exposed earth or stone band and a darker foundation. Set it on a warm off-white studio floor with a soft contact shadow. Use clean architectural profiles and gently faceted landscape forms. Render at display resolution with antialiased edges and no pixelation filter. Light it like a real scale model.

## Build the site

Generate a continuous ridge first, then sample a centreline following its crest. Construct the two masonry faces and walkway from a shared cross-section. Step the paving on steep runs, keep individual treads level and use a gentle ramp on shallower stretches. Place crenellated parapets on both sides. Keep the watchtowers vertically plumb on level pads and join the walks to real openings in their walls.

Shape the towers with battered bases, recessed archways, brick upper rooms and small tiled roofs where appropriate. Expose fractured hill rock and earth on the sides of the slab. Group trees by elevation and slope, leaving a visible strip of wall-footing at exposed bends. Give paths a little width where visitors pass at the towers.

## Light and movement

Use autumn morning sun raking across the ridge. Place soft olive, ochre and rust crowns below the grey wall, with the farthest crest cooler and less contrasty. Let actual merlons cast alternating shadows across the level walking surface.

A hiker makes a 48-second out-and-back section between two level landings. Plant each foot on the correct tread height, slow into a proper turn on the landing and reverse the stride. A stationary pair on the next tower supplies scale without obstructing the route.

## Camera and controls

Start the **Cinematic / Auto Orbit** at the opening angle. Use an orthographic camera about 35° above horizontal, with the entire base and highest point inside the frame throughout one smooth 96-second circuit. Keep the horizon level and the sun anchored to the site. Adapt the framing to the viewport without clipping a corner.

Add compact controls for **↶ 90°**, **90° ↷**, **Auto Orbit** and **Snap 90°**. Snap relative to the opening bearing. Allow drag to orbit and wheel or pinch to zoom. A manual turn or switching off Auto Orbit holds the chosen shot until the orbit resumes. Put the landmark name in one corner and a **Local Light** control in the other. Start in the daylight described above and allow manual Dawn, Midday, Golden Hour and Night presets. **Space** pauses playback, **R** resets and **H** hides the interface.

## Visual check and output

At the reverse view, the wall should still visibly rest on the ridge, with no daylight underneath the foundations. Look through the middle tower's lower opening to see the path continuing on the far side.

Use a single deterministic 96-second clock. Match position, pose, velocity, camera heading and shader phase across the loop. Check the swept paths of moving people, animals and vehicles against the scenery and each other.

Use native WebGL or any rendering library embedded in full. Generate every model, texture, sky, reflection environment and figure in code. Inline all scripts, shaders and CSS. The file must run offline with zero network requests, external assets or build steps. Return only the finished HTML source, from `<!doctype html>` through `</html>`.