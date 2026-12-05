# Aircraft Hangar

Create one complete, self-contained HTML file that renders the following photorealistic, real-time 3D miniature.

## Fixed camera and composition

Cut away the near wall of a small airfield hangar to reveal a cream-and-red fabric glider undergoing a control check. Look along its near wing toward the cockpit and tail. Place a mechanic at the cockpit and use a rolled door, tow dolly and a strip of sunlit apron to establish the hangar's scale.

Use a 27° elevated view with mild perspective. Set the glider at a shallow angle to the door and leave room at both wingtips for their silhouettes. Frame the cutaway as one complete miniature. Give exposed floors and walls thickness and leave a quiet surround beyond them. Compose for 16:9 and preserve the full shot when the window is resized.

## Geometry and materials

Loft the fuselage through cross-sections. Shape both wings with a thick leading edge, thin trailing edge and subtle fabric sag between ribs. Make the ailerons separate geometry with a visible hinge line. Support the glider at its main wheel and tail skid with a padded trestle under one wing.

Put each control surface pivot on the line connecting its two hinge pins. Use the wing-section geometry to determine the cutout around the moving surface.

## Daylight

Use summer morning sunlight through the wide hangar door. The near wing should cross from cool roof shadow into sun. Let a little warm light transmit through the thinnest fabric, and reflect the bright doorway in the canopy while retaining a view of the cockpit rim.

## Motion

Over 12 seconds the mechanic moves the control stick left, then right and back to neutral. Couple that motion to opposite aileron deflections, using their individual hinge axes so each surface clears its wing skin. Keep the aircraft and all ground-contact points fixed.

## What should be visible

A painted stripe crossing each hinge should break angle when the ailerons deflect and line up again at neutral. Check that the near tip and tail remain in frame and that the open hangar doorway stays bright without clipping the fabric highlights.

## Playback and HTML output

Open in the fixed shot and hold it indefinitely. Make **C** toggle an optional **Cinematic** mode that circles the whole miniature once over two scene loops. Keep the orbit outside the geometry, fade an obstructing cutaway wall if needed and restore the original shot on exit. **Space** pauses or resumes and **R** resets to the opening frame. Drive all motion from one deterministic clock. Match pose, velocity and shader phase at the loop seam. Check clearance along each moving object's entire path.

Use native WebGL or any rendering library embedded in full. Generate the geometry, textures, reflections and sky programmatically. Inline all code, shaders and styles so the HTML opens directly from disk with the network disabled. Use seeded variation, linear-light shading, fixed exposure, tone mapping and antialiased display-resolution rendering. Keep the picture free of pixelation, captions and watermarks. Return only the finished HTML source, beginning with `<!doctype html>` and ending with `</html>`.