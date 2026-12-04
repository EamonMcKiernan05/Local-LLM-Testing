# Eiffel Tower

Create one complete, self-contained HTML file that opens directly in a browser and renders this animated, isometric 3D landmark diorama.

## The opening view

Make a Paris miniature of the Eiffel Tower and the first stretch of the Champ de Mars. Open from above the gardens, a little off their centreline. Frame all four feet, the tip of the aerial and the lawn that leads the eye under the first floor. Use the width of the foundation square as roughly three-eighths of the tower's total height.

Give the site a rounded rectangular display base with a thin local surface layer, an exposed earth or stone band and a darker foundation. Set it on a warm off-white studio floor with a soft contact shadow. Use clean architectural profiles and gently faceted landscape forms. Render at display resolution with antialiased edges and no pixelation filter. Light it like a real scale model.

## Build the site

Build four separate, outward-splayed iron legs on stone shoes. Sample their curved inward profiles at successive elevations, join the chords with diagonal lattice members and carry the four legs into a narrowing upper shaft. Set broad platforms at about 17% and 35% of total height, with a much smaller top deck. Leave real openings below the arches and through the lattice. Use instancing for repeated bracing and give distant members a stable minimum screen width.

On the rounded tile, set out paired lawns, pale gravel paths, clipped rows of trees and a small carousel or refreshment kiosk off the main axis. Put tiny benches under the trees. Let a diagonal path thread behind one pier so the viewer can judge just how far apart the legs stand.

## Light and movement

Use clear late-morning light. The painted iron should read warm grey-brown, with thin amber edges on the sunny side and cool colour in the overlapping bracing. Make the tower throw one continuous branching shadow across the paving and onto the grass.

Run a tiny inclined lift for 24 seconds between a lower station and the first deck, then back, with a short dwell at each end. Derive the cabin position from the same curved rail used to build its guide, keep the floor level and leave room for the roof through every brace. Two visitors can stand beside the rail pointing upwards.

## Camera and controls

Start the **Cinematic / Auto Orbit** at the opening angle. Use an orthographic camera about 35° above horizontal, with the entire base and highest point inside the frame throughout one smooth 96-second circuit. Keep the horizon level and the sun anchored to the site. Adapt the framing to the viewport without clipping a corner.

Add compact controls for **↶ 90°**, **90° ↷**, **Auto Orbit** and **Snap 90°**. Snap relative to the opening bearing. Allow drag to orbit and wheel or pinch to zoom. A manual turn or switching off Auto Orbit holds the chosen shot until the orbit resumes. Put the landmark name in one corner and a **Local Light** control in the other. Start in the daylight described above and allow manual Dawn, Midday, Golden Hour and Night presets. **Space** pauses playback, **R** resets and **H** hides the interface.

## Visual check and output

On the first quarter-turn the back legs should appear through the nearer ones. Halfway round, the lift should still ride its rail and the far side of the platforms should have the same structural depth as the front.

Use a single deterministic 96-second clock. Match position, pose, velocity, camera heading and shader phase across the loop. Check the swept paths of moving people, animals and vehicles against the scenery and each other.

Use native WebGL or any rendering library embedded in full. Generate every model, texture, sky, reflection environment and figure in code. Inline all scripts, shaders and CSS. The file must run offline with zero network requests, external assets or build steps. Return only the finished HTML source, from `<!doctype html>` through `</html>`.