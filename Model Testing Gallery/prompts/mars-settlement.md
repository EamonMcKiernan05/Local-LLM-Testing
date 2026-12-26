# Mars Settlement

Build the first few buildings of a Mars settlement in a shallow hollow of red rock. A low sun shines through a veil of dust. Between two pressure modules, the green leaves of a small greenhouse glow through a strip of insulated glass. Beside it an automated brush clears a band of rust-coloured dust from a solar panel, revealing the dark blue cells underneath.

Create a **photorealistic Blender fly-through** of this compact place at full scale. **No people anywhere.** Exclude human faces and figures even in silhouettes, reflections, portraits, signs, screens and distant windows. Leave voices out of the soundtrack. Build enough of the world beyond the route to support every visible sightline, shadow and reflection.

## The first buildings

Make this a short exterior flight around a single working yard. Half-bury two cylindrical habitat modules in banked regolith. Join them behind the yard with a low enclosed connector. The greenhouse closes one side. A grounded cargo lander with its engines cold and part of a rocky crater rim fill the remaining gap. Allow a narrow view across the plain between the landing legs. Keep the yard small enough that the airlock bolts, rover tracks and fresh leaves feel part of the same place.

**Habitat doors.** Set a circular outer hatch into the flat end of each module. Fit an insulated collar, hinge blocks, closure dogs and a physical red status tab. Raise the sill above the dust on a short perforated landing with a shallow ramp. Add a sheltered equipment locker, a plugged service socket and a red stripe around the rim of the nearer module. Keep every pressure door shut.

**Greenhouse.** Give it an opaque insulated shell with a row of deeply recessed viewing panes facing the yard. Behind them, support staggered trays of salad leaves on plain aluminium racks. Route narrow feed tubes along the tray edges and place soft white grow lamps underneath the shelves above. Let moisture soften the inside corners of the glass. Through the warm interior, show the closed seal to the habitat connector. Nothing grows outdoors.

**Yard.** Park a low six-wheeled utility rover beside the lander. Give the wheels open metal treads, articulated suspension links, a folding sample arm in its cradle and a pair of dust-covered sensor lenses. Press two tracks into the loose ground leading to the actual tyres. Seat the lander pads in shallow compacted hollows. Fasten power leads into low covered cable trays wherever they cross the yard.

## One small machine against the dust

Mount a short bank of tilted solar panels on braced feet beside the greenhouse. Fit a cylindrical brush to a carriage that rides along the outer edges of one panel. Link both ends of the carriage to the same travel control and keep the rotating bristles tangent to the glass. Lay the cell grid below a thin dusty surface layer.

Clear a darker strip only where the brush has passed. Use the carriage’s furthest sweep position to drive the edge of the clean region and a slight ridge of displaced powder. Lift the brush on its return. A thin gust of dust replenishes the veil across the panel before the next sweep. Use a periodic surface mask that rejoins smoothly. Keep the other panels dusty so the difference is obvious.

## Low Martian sun

Use a muted apricot sky with a small cool glow near the sun. Cast long shadows across wind-shaped ridges and exposed angular stones. Show a little fine dust moving close to the ground where it clears the lee of a berm. Keep the denser drift local to the panel bank. Let the dim green light inside the greenhouse hold its colour against the warm rock.

## Camera

Glide across the yard in a relaxed loop using the open ground between the rover, the panel bank and the airlock as turning space. A low oblique view of the panel can catch the changing reflection and the greenhouse together. Stay outdoors and clear of all landing gear.

Choose the route freely within the space. Make one unbroken circuit near standing eye height. Keep a steady focal length, a level horizon and zero roll. Steer mostly left and right, keeping pitch close to level and never exceeding **30° up or down from horizontal**. Keep the camera and its near clipping plane clear of every surface throughout the glide. Match position, direction and velocity across the join so the camera glides straight into another pass.

## Sound and motion

Treat the soundtrack as sound picked up by a rover microphone. Use a muted motor note, a soft contact vibration when the brush engages and sparse little ticks of grit. Leave space around a gentle original bass and bell motif. Keep the sealed habitat quiet.

Synthesise original instrumental music, ambience and effects in Python at 48 kHz stereo. Keep the environment audible above the music. Derive all movement and sound from a shared repeating cycle. Preserve momentum, light, shadows and audio tails across the join. Use fixed seeds, check the full sweep of moving parts for collisions and omit the duplicate endpoint.

## Headless build

Write one self-contained `mars-settlement.py` using Python and Blender’s `bpy` API. Generate everything offline, including geometry, signs, surface maps, sky and sound. No downloaded assets, imported models, stock images, HDRIs, recordings, add-ons or manual setup. Use metres, Cycles, physically based materials, AgX and stable exposure. Keep titles and overlays out of the picture.

Use the command below for the preview. Implement `--stage verify` and `--stage final` in the same script. Each invocation must regenerate the same seeded scene and write to its own stage directory.

```sh
blender --background --factory-startup --python-exit-code 1 --python mars-settlement.py -- --stage preview --out ./mars-settlement-renders
```

## Strict visual checks and delivery

Run the stages in order. Inspect the actual renders, fix any visible faults and repeat the affected checks before advancing. State which results you could inspect.

- **Preview at 360p · 640 × 360.** Review the whole glide for proportions, geometry, object placement, camera angles, clearance and missing components. Check the physical gap between panel and greenhouse, the ramp slopes, the rover tracks at the tyres and the full reach of the carriage. Keep the landing gear planted.
- **Verify at 720p · 1280 × 720.** Inspect materials, textures, lighting, shadows and fine detail in motion at native size. Use final shading and colour management with 64–128 Cycles samples as a starting point. Inspect the moving boundary between dust and clean glass, bristle contact, the returning veil of powder and the leaves behind the panes. Make sure sunlight and grow lights remain distinct.
- **Finish at 1080p · 1920 × 1080.** Render natively in Cycles with adaptive sampling. Start with a 256-sample ceiling and a noise threshold near 0.01, adjusting for the verified moving image. Save a lossless sequence and encode a **60-second seamless film at 24 fps** with stereo sound. Reopen the export and play it across the join to check for a hitch, lighting change or audio click. Deliver `mars-settlement.py` and `mars-settlement.mp4`.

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