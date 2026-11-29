turn this image into a a photorealistic real-time 3D TINY WORLD in three.js. deliver a single self contained html file. build this image scene exactly on a rectangular chunk of land floating in a clear blue sky, in warm late-afternoon sun, as a self-running scene with no interaction, only camera movements.

THE FRAMING, the tiny world:
- The default camera view is a FIXED ORTHOGRAPHIC ISOMETRIC view, about 30 degrees down and 45 degrees around.
- Orbit by dragging, zoom by scrolling. Smooth easing.
- Cinematic mode button: a slow, elegant orbit around the island.
- Reset view button: returns to the FIXED ORTHOGRAPHIC ISOMETRIC view.

THE LOOP: one seamless loop of about 24 seconds. Every motion is built from the loop time, so the last frame flows straight into the first with no jump.

TESTING PROTOCOL

You must test the actual rendered output in a **local headed Chromium**, using the browser MCP/Playwright tools. Do not rely on code inspection or unit tests. Do not claim a feature works unless you have seen it.