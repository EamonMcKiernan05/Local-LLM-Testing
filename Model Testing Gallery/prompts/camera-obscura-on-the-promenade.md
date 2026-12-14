# The Camera Obscura on the Promenade

Place a hexagonal camera obscura hut at the elbow of a seaside promenade. Inside, a round white table carries a faint image of the same red signal mast visible at the far end of the model. Let the orbit reveal the mast, the little rooftop optical head and the image on the table in turn.

## Build the miniature

Construct a photorealistic, freestanding 3D mini-world on a solid, neatly cut base. Use metres internally and give walls, slabs and visible backs their true thickness. Set it against a quiet neutral backdrop. Keep the whole miniature in frame, filling roughly three quarters of the available width in the opening three-quarter view.

Give the hut one fixed cutaway face, a light-trap entrance with two staggered partitions, a black-lined chamber and a shallow dished viewing table. Above it, build a locked optical head with a lens barrel and a folding mirror that directs the view down the tube. Include a stretch of paved promenade, the two-armed signal mast, iron railings and a closed kiosk. The short arm of the mast provides a recognisable asymmetric feature.

## Materials and workmanship

Use tarred felt above the roof, chalky painted boarding outside, soot-dark flocking in the optical tube and matte warm-white plaster on the table. Age the roof edge and the threshold where rain and boots reach them. Give the lens two faint surface reflections and a dark retaining ring with enough depth to shade its edge.

## Two fixed lighting setups

For **Clear Promenade**, light the mast and kiosk from the side with late afternoon sun. The projected mast should have a warm bright face and a cooler shadow, visible only after the viewer sees past the dark inner partition. Keep direct sun physically out of the viewing chamber and make the exterior pavement bright but textured.

For **Sea Haze**, use a broad, soft sky over the same fixed subject. Lower the local contrast of the projected scene and reveal a little more interior detail near the entrance. The projection should remain the only shaped image on the table.

Start with the first setup. Shade in linear HDR and use energy-conserving materials. Decode colour textures from sRGB, keep roughness and normal data linear, and apply one filmic tone-mapping and display conversion at the end. Lock base exposure and white balance across both setups. Let the physical size of each source govern penumbra width. Use local occlusion in tight joins and reserve room-scale shadow for the actual light blockers.

## Rendering the detail

Render the exterior once per light setting from the optical head’s fixed position and axis. Project that in-file render through a circular field stop onto the table, with the image orientation consistent with the lens and fold mirror. Allow mild edge falloff. Use enclosed-room occlusion for the chamber, even on the cut face. The orbiting viewer must never become the source of the projection.

Use smooth antialiasing at display resolution. Omit pixelation, pixel-size controls and stylised dithering. Cache static light transport or reflection data where useful and evaluate view-dependent highlights from the current camera. Filter fine surface patterns and repeated details as their screen footprint shrinks.

## Cinematic camera

Open looking past the tall red mast towards the optical head. As the orbit rounds the cut face, frame the actual short arm and its small image together, then let the entrance partitions explain how the chamber stays dark.

Keep the scene static. All geometry, props and source positions remain fixed within each preset. Only the camera moves automatically. Start in **Cinematic** with a 60-second, 360° orthographic orbit around the miniature. Keep the horizon level and match framing, elevation and speed at the loop seam. Allow drag to take over, wheel or pinch to zoom, and Cinematic to resume from the current bearing.

Provide **Pause**, **Reset View** and a **Light** selector with the two names above. Keep a shared **Exposure** adjustment from −2 to +2 EV, starting at zero. Use **Q** for shadow and reflection quality and **H** to hide or restore the panel. A lighting change must preserve the camera pose, zoom, exposure adjustment and paused state so both setups can be compared on the same frame.

## What to check

Stop at two bearings that can see the table. The projected mast must stay registered to the same patch of plaster while its apparent shape changes with viewing angle. Changing light should update both scenes together and maintain the lifelike contrast between exterior, entrance and screen.

Inspect a full orbit under each light, including the reverse of the model. Revisit the same bearing to verify stable shadow edges, grounded contact points and a clean seam as the orbit repeats.

## Single-file delivery

Return only one complete, self-contained HTML file. Use any rendering libraries or native browser graphics APIs you choose. Embed every required library runtime, dependency, shader and style in the HTML. Generate the geometry, surface maps, signage, sky and reflection environments procedurally in the file. Include no external assets or embedded stock imagery. The file must open directly from disk and run offline with networking disabled, without a server, companion files, installation or a viewer build step. Resize to the window and keep the controls crisp.