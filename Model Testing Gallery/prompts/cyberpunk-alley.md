# Cyberpunk Alley

Build a rain-soaked side street in a near-future city. An alley bends around the back of a wedge-shaped noodle shop and opens onto the same street. High on the shop corner, a luminous orange carp swims around a wraparound sign. From inside the alley you can follow its journey in the wet pavement before you see the sign itself.

Create a **photorealistic Blender fly-through** of this compact place at full scale. **No people anywhere.** Exclude human faces and figures even in silhouettes, reflections, portraits, signs, screens and distant windows. Leave voices out of the soundtrack. Build enough of the world beyond the route to support every visible sightline, shadow and reflection.

## Keep the city close

Use the width of a small commercial block. Stacked flats, a low service bridge and a bend in the road conceal the street ends. A narrow gap between buildings shows a much taller tower with a few lit windows and an aircraft warning light in the haze. Put most of the architecture within reach of the street lamps.

- **Noodle shop.** Round off the sharp corner with a curved glass window under the sign. Inside, put red stools against a steel counter, stacked bowls on a shelf, a soup urn with a clamped lid and a run of small menu tiles illustrated with simple food drawings. Steam has clouded the upper glass. The shutter is down over the serving hatch but a warm strip lamp still lights the counter.
- **Street frontage.** Fit a repair kiosk into the next bay with a ribbed shutter, a lit key-cutting symbol and a row of parcel lockers set flush with the wall. Add a kerbside charging post beside a parked electric delivery scooter. Run its thick lead from the socket to a recessed port on the scooter with enough slack to hang naturally. Rest the scooter on its stand.
- **Back alley.** Change from glossy public cladding to glazed blockwork and patched concrete. Expose the kitchen extractor, insulated pipes turning around a lintel, bolted cable trays and a bank of outdoor condenser units. Mount the fans behind wire guards. Leave an open path between a stack of returnable drinks crates and a service door with a recessed amber light.
- **Above the alley.** A glazed walkway crosses between the upper floors. Give it deep beams, joints, internal floor lighting and a clear underside. Let a strip of night sky remain visible between the bridge and the far wall. Keep air vents and signs clear of each other.

## A moving sign that lights the street

Make a continuous curved display around the corner. Generate the fish with layered translucent fins, a bright scale pattern and a tail that lags behind the body. Map its motion by distance along the sign, preserving its shape through the curve. Close the circuit on the concealed rear of the display. Let individual pixels resolve only nearby. A faint fixed outline of a bowl keeps the sign legible while the fish is out of view.

Use the changing emissive surface to cast orange light onto the facing wall, the seat of the scooter and the street below. A cool cyan pharmacy cross farther down the road and the small amber service light give the shadows colour. Keep enough unlit wall for the moving reflection to stand out.

Use a continuous paved surface with a thin procedural wet coat, slight depressions and drain channels. Break reflections at the kerb and across the rougher repairs. Confine rain to exposed areas, shelter the paving under the bridge and let the extractor plume bend into the alley. Recycle rain out of sight and keep the fan rotation and drifting vapour smooth at the loop.

## Camera

The two mouths of the alley make a natural circuit with the shopfront. Choose either direction. Give the wet road a little space in the lower view so the fish can appear by reflection, without tipping the camera down to follow it.

Choose the route freely within the space. Make one unbroken circuit near standing eye height. Keep a steady focal length, a level horizon and zero roll. Steer mostly left and right, keeping pitch close to level and never exceeding **30° up or down from horizontal**. Keep the camera and its near clipping plane clear of every surface throughout the glide. Match position, direction and velocity across the join so the camera glides straight into another pass.

## Sound and motion

Place a low compressor hum behind the service door, a fan whirr above the kitchen and separate rain sounds on the road and sheet-metal hood. Let the bridge screen out some of the rain. Use a subdued analogue synth bass and a glassy, original upper line.

Synthesise original instrumental music, ambience and effects in Python at 48 kHz stereo. Keep the environment audible above the music. Derive all movement and sound from a shared repeating cycle. Preserve momentum, light, shadows and audio tails across the join. Use fixed seeds, check the full sweep of moving parts for collisions and omit the duplicate endpoint.

## Headless build

Write one self-contained `cyberpunk-alley.py` using Python and Blender’s `bpy` API. Generate everything offline, including geometry, signs, surface maps, sky and sound. No downloaded assets, imported models, stock images, HDRIs, recordings, add-ons or manual setup. Use metres, Cycles, physically based materials, AgX and stable exposure. Keep titles and overlays out of the picture.

Use the command below for the preview. Implement `--stage verify` and `--stage final` in the same script. Each invocation must regenerate the same seeded scene and write to its own stage directory.

```sh
blender --background --factory-startup --python-exit-code 1 --python cyberpunk-alley.py -- --stage preview --out ./cyberpunk-alley-renders
```

## Strict visual checks and delivery

Run the stages in order. Inspect the actual renders, fix any visible faults and repeat the affected checks before advancing. State which results you could inspect.

- **Preview at 360p · 640 × 360.** Review the whole glide for proportions, geometry, object placement, camera angles, clearance and missing components. Check that both alley openings connect to the street, the scooter and lead stay clear of the path and the fish retains its proportions around the corner.
- **Verify at 720p · 1280 × 720.** Inspect materials, textures, lighting, shadows and fine detail in motion at native size. Use final shading and colour management with 64–128 Cycles samples as a starting point. Follow the moving orange light across the wet repairs and window. Check for rain under solid cover, shimmering display pixels or a fish reflection that moves independently of the sign.
- **Finish at 1080p · 1920 × 1080.** Render natively in Cycles with adaptive sampling. Start with a 256-sample ceiling and a noise threshold near 0.01, adjusting for the verified moving image. Save a lossless sequence and encode a **60-second seamless film at 24 fps** with stereo sound. Reopen the export and play it across the join to check for a hitch, lighting change or audio click. Deliver `cyberpunk-alley.py` and `cyberpunk-alley.mp4`.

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