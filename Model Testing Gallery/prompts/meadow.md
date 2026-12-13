A Meadow on a Tortoise

Build a fantastical but photographically convincing miniature pasture on the shell of a giant tortoise. Its slow gait gently sloshes two natural rain cups in the shell while a little shepherd’s shelter rides on top.

The miniature

Make a photorealistic real-time Three.js mini-world diorama. Give the bounded landscape a connected top, volumetric sides and a finished back. Compose it to fill roughly three quarters of the opening view. Use one daylight sun, soft sky fill and contact shadows consistent with terrain and structures. Fit the glistening cups into depressions between distinct scutes and bind the shelter to a turf saddle. Let a grass bank taper down to each outer rim. On the small sandy base beneath, a ring of footprints gives the tortoise a route.

Daylight and materials

Use warm side light and blue sky fill. Give the shell fine worn growth rings, the turf a visibly rooted fringe and each wet cup a suggestion of reflected sky and shelter. Preserve the silhouette of the lifted front foot.

Environmental motion

Animate a supported walking cycle along the compact base. Transfer weight from foot to foot and feed the resulting pitch and roll into the local gravity seen by the water cups. Their free surfaces lag and oscillate around world horizontal.
One cup has a low outlet that spills only on a sufficiently strong roll. Escaping water follows a groove through the grass and drips off a scute. Keep feet planted in their stance phase and blades rooted on the moving shell.
Cinematic camera

Give the opening three-quarter view enough height to see the cups and enough side profile to read the animal. Keep its little walking path inside the orbit of the tableau.

Start with Cinematic on. Move the camera through a continuous 360° orbit around a fixed point at the visual centre of the diorama, one full revolution about every 90 seconds. Use an elevated orthographic three-quarter view, stable radius, level horizon and constant angular speed through the loop seam. Keep the entire miniature framed with a little sky or breathing room on every bearing. Keep terrain, sunlight, weather and simulation in world coordinates.

Show a labelled Cinematic toggle. Dragging takes over with damped manual orbit. Wheel or pinch zooms within bounds. Re-enabling Cinematic eases back onto the circle from the current bearing. Reset View restores the opening composition. Camera controls must preserve the current physical state.

Physics check

Add “Rest tortoise”. Finish the current weight transfer, halt the feet and let the two pools finish oscillating independently. The external breeze still moves the grass on its back.

Build and output

Deliver one self-contained HTML file that opens locally and works offline. Inline the actual Three.js runtime, scene code, shaders, UI and styles. Generate every mesh, texture, sky, reflection environment and particle in code. Use no external assets, runtime downloads, companion files or build step for the viewer.

Use a fixed seed for placement and repeatable forcing. Advance physics independently of render rate. Instance fine vegetation, reuse particles and cap pixel ratio. Start with the scene alive and demonstrate its main event automatically. Allow the viewer to repeat the physics check. If browser testing is available, inspect the event from both sides and run Cinematic through a complete revolution and a manual takeover. Return only the finished HTML.