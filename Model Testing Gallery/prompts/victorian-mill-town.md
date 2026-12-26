# Victorian Mill Town

Build a northern English mill town just before sunrise on a snowy winter morning in the late Victorian period. The street lamps are still lit. Through a tall arched window, an enormous iron flywheel turns in a warm engine house. Every spoke sends a slim shadow across the frosted glass of the tram shelter opposite.

Create a **photorealistic Blender fly-through** of this compact place at full scale. **No people anywhere.** Exclude human faces and figures even in silhouettes, reflections, portraits, signs, screens and distant windows. Leave voices out of the soundtrack. Build enough of the world beyond the route to support every visible sightline, shadow and reflection.

## The junction at the mill gates

Keep to a small junction between a red-brick textile mill, a corner shop and the end of a terrace. A railway viaduct crosses the downhill street. Through one arch show the steep roofs and chimney pots of the next row of houses, softened by snowfall. The uphill side turns behind the mill lodge. A high brick wall with a stone coping closes the yard.

**Mill entrance.** Pair heavy sandstone gateposts with black iron gates and a narrow wicket. Recess the lodge door under a slate hood. Give the porter’s window a ledger, a wooden stool and a row of hooks on the wall. Run a line of tall cast-iron windows along the main building. Use brick arches with pale keystones and deep sills carrying thin caps of snow. A block of lettering set into the brickwork reads Calder Mill.

**Corner shop.** Use a splayed entrance on a worn stone step. Behind green-painted glazing bars show rows of square tea tins, a brass scale with nested weights, oatmeal sacks and parcels in brown paper. A striped roller blind is tied up above an enamel sign. Give the adjacent houses recessed front doors, boot scrapers, narrow fanlights, lace curtains and cellar grilles set against the pavement. Keep the windows mostly dark.

**Street.** Embed a pair of tram rails into granite setts. Bring them round the bend at a constant gauge, with narrow strips of slush beside the metal. Put a little glazed waiting shelter on the widened pavement opposite the engine house. Build it with an iron crest, a timber seat and decorative openings beneath the eaves. Fit a gas lamp beside it, its flame protected by glass. Leave the view through the shelter clear enough to catch the mill lights.

## Behind the arched glass

Build a complete visible section of a working steam engine. Put a large spoked flywheel on a shaft carried by bolted bearing pedestals. Offset a crank pin on the shaft and connect it through a rigid rod to a crosshead confined to straight guides. Solve the crosshead position from the crank angle and fixed rod length. Let a wide drive belt climb from a pulley towards a guarded opening in the ceiling. Keep the spokes, belt and crank in agreement.

Set the wheel parallel to the street, a little way behind the window. A warm source on the far side casts the turning shadow through a band of clear glazing onto the shelter. Leave the central panes mostly clear, with moisture and frost at the cooler edges. Make the machine readable through the iron glazing bars.

Use pale blue dawn light on the snow and warm gaslight on the brick. Lay thicker snow on horizontal stone, thinner patches over worn setts and almost none under the projecting shop blind. Drift small flakes through the lamplight, hiding their return above the roofs. Keep accumulation stable.

## Camera

Use the broad junction to ease past the shelter and see the wheel between its iron uprights. A sideways turn can trade the warm engine-house view for the terraces through the viaduct. Keep the route clear of the shelter roof and lamp.

Choose the route freely within the space. Make one unbroken circuit near standing eye height. Keep a steady focal length, a level horizon and zero roll. Steer mostly left and right, keeping pitch close to level and never exceeding **30° up or down from horizontal**. Keep the camera and its near clipping plane clear of every surface throughout the glide. Match position, direction and velocity across the join so the camera glides straight into another pass.

## Sound and motion

Let the crank produce a soft double beat through the brick and glazing. Mix in a low belt sound, light wind under the arch and the occasional tick of a cooling lamp cap. Write a quiet chamber piece with low strings and a few piano notes.

Synthesise original instrumental music, ambience and effects in Python at 48 kHz stereo. Keep the environment audible above the music. Derive all movement and sound from a shared repeating cycle. Preserve momentum, light, shadows and audio tails across the join. Use fixed seeds, check the full sweep of moving parts for collisions and omit the duplicate endpoint.

## Headless build

Write one self-contained `victorian-mill-town.py` using Python and Blender’s `bpy` API. Generate everything offline, including geometry, signs, surface maps, sky and sound. No downloaded assets, imported models, stock images, HDRIs, recordings, add-ons or manual setup. Use metres, Cycles, physically based materials, AgX and stable exposure. Keep titles and overlays out of the picture.

Use the command below for the preview. Implement `--stage verify` and `--stage final` in the same script. Each invocation must regenerate the same seeded scene and write to its own stage directory.

```sh
blender --background --factory-startup --python-exit-code 1 --python victorian-mill-town.py -- --stage preview --out ./victorian-mill-town-renders
```

## Strict visual checks and delivery

Run the stages in order. Inspect the actual renders, fix any visible faults and repeat the affected checks before advancing. State which results you could inspect.

- **Preview at 360p · 640 × 360.** Review the whole glide for proportions, geometry, object placement, camera angles, clearance and missing components. Check the wheel’s full clearance, the crank travel and the line of sight from the lit window to the shelter. Confirm the tram rails pass naturally through the junction.
- **Verify at 720p · 1280 × 720.** Inspect materials, textures, lighting, shadows and fine detail in motion at native size. Use final shading and colour management with 64–128 Cycles samples as a starting point. Inspect the moving shadows through both sets of glazing. Look for a stretching rod, flickering spokes, snow entering the shop and winter whites losing shape around the lamps.
- **Finish at 1080p · 1920 × 1080.** Render natively in Cycles with adaptive sampling. Start with a 256-sample ceiling and a noise threshold near 0.01, adjusting for the verified moving image. Save a lossless sequence and encode a **60-second seamless film at 24 fps** with stereo sound. Reopen the export and play it across the join to check for a hitch, lighting change or audio click. Deliver `victorian-mill-town.py` and `victorian-mill-town.mp4`.

You have a shared remote Blender render box for this job — a rented Vast.ai GPU instance reached over Tailscale. Use it for every render: test renders, previews and the final video.

SSH (passwordless, your key is already installed):
  ssh root@100.93.165.79

It is shared with other agents. Work only in your own directory on the box — create /root/work/<your-session-name>/ first. Never delete other agents' files, never reboot the instance, and never stop or delete the Vast instance.

Blender 5.2.6 LTS headless is installed as:
  blender-headless --python /root/work/<your dir>/script.py
(The wrapper runs blender --background --factory-startup --python-exit-code 1.) Because --factory-startup is used, the default is CPU rendering — you MUST enable the GPU at the top of your script:

  import bpy
  prefs = bpy.context.preferences.addons['cycles'].preferences
  prefs.compute_device_type = 'OPTIX'
  prefs.refresh_devices()
  for d in prefs.devices:
      d.use = (d.type == 'OPTIX')
  sc = bpy.context.scene
  sc.render.engine = 'CYCLES'
  sc.cycles.device = 'GPU'

The box has four RTX 4090 GPUs (24 GB VRAM each, 24,564 MiB per card), shared by all agents. Host CPU: AMD EPYC 9354, 128 cores; RAM: 251 GB. Check which card is free before a big render:
  ssh root@100.93.165.79 'nvidia-smi --query-gpu=index,memory.used,memory.total --format=csv,noheader'
Pick a free card and pin your render to it (otherwise Blender uses all four cards and fights the other agents):
  CUDA_VISIBLE_DEVICES=<index> blender-headless --python /root/work/<your dir>/script.py

Test renders and previews:
- Render them into /root/work/<your dir>/previews/ and KEEP THEM ON THE VM.
- You may fetch a preview to a local temp file to look at it, but do not copy previews into your Windows workspace.
- Check your test preview image before starting a final render.

Final video:
- Render the final video to /root/work/<your dir>/final/<name>.mp4 on the VM. Use Blender's FFMPEG output or PNG frames + /usr/bin/ffmpeg (ffmpeg is installed).
- Disk is only ~30 GB free on the filesystem, shared with the other agents — delete frame sequences you no longer need after the mp4 is written.
- Copy ONLY the finished video back to your workspace on this Windows PC. Run this from your current working directory:
  scp root@100.93.165.79:/root/work/<your dir>/final/<name>.mp4 .
stalled).
- Disk is only ~30 GB free on the filesystem, shared with the other agents — delete frame sequences you no longer need after the mp4 is written.
- Copy ONLY the finished video back to your workspace on this Windows PC. Run this from your current working directory:
  scp root@100.93.165.79:/root/work/<your dir>/final/<name>.mp4 .