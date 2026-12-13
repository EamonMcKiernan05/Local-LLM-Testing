# The Four Signals of Caldera City

Create a complete coastal city built inside a breached caldera. Relay one visual signal from a harbour mast through a garden semaphore and a ridge tower to a custom-house shutter above the sea gate.

## World and daylight

Build a full-scale, photorealistic Three.js scene in perspective. Space the named locations far enough apart for the viewer to travel through them. Give close objects backs and thickness, carry detail around bends and extend the landscape to the visible horizon in every direction the flight reveals.

Use clear golden-hour daylight and blue fill in the caldera’s shade. Build open loggias, grassy terraces, a terracotta market roof and a natural breach wide enough to offer a true view of the outer sea. Make each district recognisable at rooftop and street height.

## Water and wind

The ocean enters through the breach and fills the entire inner harbour on the same mesh. Incoming swells lose energy round the inner headland, leaving longer reflections of the coloured shutters in the quiet basin. Let the wind reach the ridge grass before the sheltered garden.

Use exactly one stationary water object for the entire scene, a single connected, indexed Three.js mesh with shared vertices. Fix its world transform, footprint and mean level. Extend it under the banks and beyond the longest view. Where it meets land, keep terrain and water overlapping even at maximum trough. Animate waves by bounded vertical displacement and surface shading. Paint foam and wakes on that same mesh. No separate tiles or water strips. At every phase there must be zero visible gaps at the shoreline or inside the water surface.

## People, wildlife and motion

Each signaler turns or lifts real equipment in sequence and restores it before the lap ends. A little dispatch boat completes one marked harbour circuit while pedestrians make fixed loops in the garden and custom-house court. Keep the display flags within separate bounded sweeps.

Choreograph every moving element on one fixed **96-second master loop**, driven by elapsed simulation time. At 96 seconds every actor, prop and effect must match its opening position, orientation, pose and velocity. Fit whole stride, wheel or wingbeat cycles to each applicable path. Make wind, vegetation, clouds, waves, wakes and shadows periodic too. Carry wake history across the seam. An actor that leaves the frame must physically complete its route.

## Cinematic flight

Open at the harbour mast, fly through the market’s high central aisle, climb the garden switchbacks, crest the ridge beside the tower, descend outside the caldera wall and return through the sea breach past the custom-house shutter to the mast.

**Keep the camera FLAT, with ONLY tilting UP and DOWN, and TURNING LEFT and RIGFHT; keep camera motion SMOOTH and AVOID any SHARP TURNS or SNAPPING*

Start with **Cinematic** on. Fly the complete route on a smooth closed 3D path in one uninterrupted take. Use foreground parallax, changes of altitude and deliberate reveals. Match position, heading, speed, bank and lens across the seam. In Manual, keep the camera on its safe flight path while drag adjusts the view and wheel or pinch changes the lens. Re-enable Cinematic with a gentle return to the authored framing. **Pause** holds the master clock for inspection. **Reset View** restarts the complete take.

## What to check

Time each handoff so the incoming signal is still visible when the next station answers. As the camera comes through the breach, let it catch the last shutter opening both on the wall and in the water beside the dispatch boat. At the seam all four signals, the boat, the pedestrians and the continuous bay must match their opening states.

Check the camera’s near plane at its widest lens and each actor’s full swept volume between waypoints, including the last-to-first segment. Test against solid terrain, trees, rocks, walls, buildings and the other actors at the same instant. Include limbs and carried gear. Keep intended contacts stable and reroute any segment that clips. Inspect the water at grazing angles at both crest and trough. Compare equivalent frames from two full laps and step through the seam.

## Output

Return only one complete, self-contained HTML file that opens locally and runs offline. Inline the actual Three.js runtime, JavaScript, shaders, styles and controls. Generate all meshes, textures, skies and any sound procedurally from a fixed seed. Use no external assets, downloads or companion files. Fill the window, handle resize, instance repeated details and cap pixel ratio for smooth playback.