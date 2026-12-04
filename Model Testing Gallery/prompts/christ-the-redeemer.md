# Christ the Redeemer

Create one complete, self-contained HTML file that opens directly in a browser and renders this animated, isometric 3D landmark diorama.

## The opening view

Build Christ the Redeemer atop Corcovado in Rio de Janeiro. Open from above the public viewing terrace, facing the statue with both hands clear against the sky. Place the terraces, stairs and steep wooded slopes around the monument. Keep the head and arms as the strongest outline, with a sliver of city far below for scale.

Give the site a rounded rectangular display base with a thin local surface layer, an exposed earth or stone band and a darker foundation. Set it on a warm off-white studio floor with a soft contact shadow. Use clean architectural profiles and gently faceted landscape forms. Render at display resolution with antialiased edges and no pixelation filter. Light it like a real scale model.

## Build the site

Shape the standing figure with a gently bowed head, a broad horizontal arm span nearly equal to the height of the figure, flattened Art Deco folds and open hands. Taper the sleeves toward the wrists and model the robe hanging from the arms into the torso. Give the stone pedestal real depth and leave space below each arm.

Form the viewing platforms and their balustrades at several levels, with stairs joining real landings. Set a little section of the Corcovado rack railway on the lower, wooded station side. The track should follow the slope and finish outside the principal view. Keep the visitors on the terrace and reserve the track corridor for a small red train.

## Light and movement

Use bright coastal morning light with soft blue fill below the arms. Generate a restrained, fine triangular soapstone mosaic across the figure in surface coordinates. Let the motif dissolve into pale grey-green at viewing distance. Keep the surrounding Atlantic Forest deeper green and less reflective than the monument.

Over 48 seconds the train rolls slowly out along the visible track, dwells and reverses to the same platform as a short shunting movement. Match wheel rotation to travel and align the body to the rails. Give it sufficient length of clear track at both stopping points.

## Camera and controls

Start the **Cinematic / Auto Orbit** at the opening angle. Use an orthographic camera about 35° above horizontal, with the entire base and highest point inside the frame throughout one smooth 96-second circuit. Keep the horizon level and the sun anchored to the site. Adapt the framing to the viewport without clipping a corner.

Add compact controls for **↶ 90°**, **90° ↷**, **Auto Orbit** and **Snap 90°**. Snap relative to the opening bearing. Allow drag to orbit and wheel or pinch to zoom. A manual turn or switching off Auto Orbit holds the chosen shot until the orbit resumes. Put the landmark name in one corner and a **Local Light** control in the other. Start in the daylight described above and allow manual Dawn, Midday, Golden Hour and Night presets. **Space** pauses playback, **R** resets and **H** hides the interface.

## Visual check and output

When the camera turns side-on, the arms should gain visible thickness and the robe should remain fully modelled behind them. From the rear, the railway should resolve below the pedestal with no train, tree or hillside intersecting the track.

Use a single deterministic 96-second clock. Match position, pose, velocity, camera heading and shader phase across the loop. Check the swept paths of moving people, animals and vehicles against the scenery and each other.

Use native WebGL or any rendering library embedded in full. Generate every model, texture, sky, reflection environment and figure in code. Inline all scripts, shaders and CSS. The file must run offline with zero network requests, external assets or build steps. Return only the finished HTML source, from `<!doctype html>` through `</html>`.