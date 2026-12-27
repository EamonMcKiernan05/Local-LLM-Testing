# Medieval London Bridge

Reimagine a short reach of London Bridge in the fifteenth century. At street level it feels like an ordinary lane, hemmed in by timber houses and little shops. A break between the buildings suddenly lets in the low sun, the roar of the Thames and a sideways view of those same houses hanging far out over fast water.

Create a **photorealistic Blender fly-through** of this compact place at full scale. **No people anywhere.** Exclude human faces and figures even in silhouettes, reflections, portraits, signs, screens and distant windows. Leave voices out of the soundtrack. Build enough of the world beyond the route to support every visible sightline, shadow and reflection.

## Build a street over a river

Design a plausible period interpretation of the neighbourhood around the chapel of St Thomas. Let a short row of properties occupy both edges of a stone bridge. Keep the road straight, narrow and shared across its width. Use projecting upper floors, shop signs and a distant gatehouse to shorten the long sightline. Beneath the street, carry the houses on deep stone piers, stout arches and timber extensions with diagonal braces. Build the structure all the way down into the river.

Keep two generous breaks in the river-facing row on either side of a small group of shops. One is a widened patch of paving near the chapel, the other a little loading place with a hand winch. Give both a low stone parapet. Through them, allow views along the backs of the houses as well as straight across the Thames. Keep the chapel’s main volume and all hoisting gear out of these openings.

## Street side and water side

- **Houses.** Mix two-storey homes with a few taller jettied properties, each built on a narrow plot. Seat projecting floor beams on the timber posts below. Use lime plaster between dark oak members, small shuttered windows, steep tiled roofs, brick chimney shafts and lead flashing where roofs meet. Let the upper rooms take most of the light from the street.
- **Shops.** Give a mercer a hinged shutter serving as a counter, with folded lengths of madder red and dark blue cloth, a wooden measure and a locked chest. Opposite, place a cutler’s small display of household shears, buckles and plain horn handles. Use painted signs shaped like shears and a roll of cloth on real iron brackets. Leave a clear middle lane between the counters.
- **Chapel.** Distinguish the building from the shops with dressed pale stone, a pointed doorway set well back, fine window tracery and small pieces of geometrically patterned coloured glass. Let its buttresses descend to a broader pier. A worn step and a plain iron ring on the oak door are enough at the threshold.
- **River frontage.** Give the backs of the houses different projections, enclosed bays, narrow galleries and boarded store doors. Show the bearing ends of braces against the masonry. Leave a folded length of rope and a bound wool bale at the winch. Across the water, restrict the skyline to tiled roofs, timber wharves, moored vessel masts and church spires fading into haze.

## The tide under the houses

Build **one fixed, connected Thames mesh** continuing beneath every arch and into both banks. Hold the timber defences around the piers firmly in the water. Form a strong directional current, squeezed into bright, broken runs between the piers and curling into softer eddies downstream. Use a looping flow field for the surface normals and foam flecks. Keep the water travelling in one direction across the join. Break up the long reflection of the houses without losing it.

Catch the projecting beams with warm light bouncing off the river. Give the lane cool shade, with bright cuts across the paving at the two openings. Let a loose edge of shop cloth stir in the same draught that reaches the loading place.

## Camera

A level loop can use the lane on one side and open air just outside the river frontage on the other. Space the breaks to allow broad turns over the low parapets at the same height. Keep the camera far enough out to see neighbouring arches in a sideways glance. There is no need to dive beneath the bridge.

Choose the route freely within the space. Make one unbroken circuit near standing eye height. Keep a steady focal length, a level horizon and zero roll. Steer mostly left and right, keeping pitch close to level and never exceeding **30° up or down from horizontal**. Keep the camera and its near clipping plane clear of every surface throughout the glide. Match position, direction and velocity across the join so the camera glides straight into another pass.

## Sound and motion

Let the rush of water sound muffled between the houses and open out towards the river. Add the strain of timber, a loose ring knocking against the winch and a distant bell. Give the music a quiet original line for a bowed fiddle and a plucked lute.

Synthesise original instrumental music, ambience and effects in Python at 48 kHz stereo. Keep the environment audible above the music. Derive all movement and sound from a shared repeating cycle. Preserve momentum, light, shadows and audio tails across the join. Use fixed seeds, check the full sweep of moving parts for collisions and omit the duplicate endpoint.

## Headless build

Write one self-contained `medieval-london-bridge.py` using Python and Blender’s `bpy` API. Generate everything offline, including geometry, signs, surface maps, sky and sound. No downloaded assets, imported models, stock images, HDRIs, recordings, add-ons or manual setup. Use metres, Cycles, physically based materials, AgX and stable exposure. Keep titles and overlays out of the picture.

Use the command below for the preview. Implement `--stage verify` and `--stage final` in the same script. Each invocation must regenerate the same seeded scene and write to its own stage directory.

```sh
blender --background --factory-startup --python-exit-code 1 --python medieval-london-bridge.py -- --stage preview --out ./medieval-london-bridge-renders
```

## Strict visual checks and delivery

Run the stages in order. Inspect the actual renders, fix any visible faults and repeat the affected checks before advancing. State which results you could inspect.

- **Preview at 360p · 640 × 360.** Review the whole glide for proportions, geometry, object placement, camera angles, clearance and missing components. Check that the openings clear the parapets and upper storeys, both sides of the shops occupy the same plots and the stonework genuinely supports the chapel and houses.
- **Verify at 720p · 1280 × 720.** Inspect materials, textures, lighting, shadows and fine detail in motion at native size. Use final shading and colour management with 64–128 Cycles samples as a starting point. Follow the water through several visible arch mouths. Check the current direction, timber shadows, projecting floor joints and the visibility of the river beneath the overhangs.
- **Finish at 1080p · 1920 × 1080.** Render natively in Cycles with adaptive sampling. Start with a 256-sample ceiling and a noise threshold near 0.01, adjusting for the verified moving image. Save a lossless sequence and encode a **60-second seamless film at 24 fps** with stereo sound. Reopen the export and play it across the join to check for a hitch, lighting change or audio click. Deliver `medieval-london-bridge.py` and `medieval-london-bridge.mp4`.

For remote rendering, this workspace includes only this run’s local project folder and its newly allocated remote folder. Follow the supplied host instructions. Use the installed tools, but never inspect other jobs or reuse their files. If no remote folder can be allocated safely, stop and report the problem.

DO NOT TOUCH OR LOOK AT ANY FILES OUTSIDE THIS WORKSPACE OR IN ANY OTHER DSH WORKSPACES. DO NOT READ OR COPY CODE FROM ANY OTHER WORKSPACES.

You have a shared remote Blender render box for this job — a rented Vast.ai GPU instance reached over Tailscale. Use it for every render: test renders, previews and the final video.

MANDATORY WORKSPACE RULE — MODEL NAME + SCENE + UNIQUE RUN ID
DO NOT TOUCH OR LOOK AT ANY FILES OUTSIDE THIS WORKSPACE OR IN ANY OTHER DSH WORKSPACES. DO NOT READ OR COPY CODE FROM ANY OTHER WORKSPACES.
The only project locations for this task are the current isolated Windows workspace and ONE remote run directory allocated below. The installed tools and the GPU/disk checks below are allowed. Never inspect other projects, sibling folders or old outputs for examples, source, assets or dependencies. Do not enumerate the shared root. Never render on Windows. These host instructions supersede any generic local Blender command in the scene brief.

SSH (passwordless, existing key): ssh root@100.81.251.18
Required remote path: /root/work/<actual-model-id>/<scene-slug>-<unique-run-id>/
Never omit the model. Use the actual model ID for this session, not an agent role, provider, workspace name, “lead” or the scene name. Lowercase it and replace separators, spaces and punctuation other than hyphens and dots with hyphens. Use the scene’s required file stem for the scene slug. If you cannot identify the model reliably, ask before uploading anything. Do not guess. Never reuse a run directory between sessions, even for identical models and prompts.

1. ALLOCATE ONCE. In local PowerShell, set $Model and $Scene to the actual values before running this block. The final mkdir is deliberately exclusive. If any step fails, STOP. Never fall back to a shared path or another agent's folder.

$Remote = 'root@100.81.251.18'
if ([string]$Model -cnotmatch '^[a-z0-9][a-z0-9.-]*$' -or [string]$Scene -cnotmatch '^[a-z0-9][a-z0-9-]*$' -or $Model -in @('lead','agent','model','unknown') -or $Model -eq $Scene) { throw 'Set real model ID and scene slug first' }
$Run = [guid]::NewGuid().ToString('N')
$Base = "/root/work/$Model"
$Job = "$Base/$Scene-$Run"
$Actual = ssh -o BatchMode=yes $Remote "set -eu; umask 077; mkdir -p '$Base'; test ! -L '$Base'; mkdir '$Job'; cd '$Job'; test x`$(pwd -P) = x'$Job'; mkdir previews verify final frames logs tmp; pwd -P"
if ($LASTEXITCODE -ne 0 -or @($Actual).Count -ne 1 -or $Actual -cne $Job) { throw 'Remote job folder not verified' }
Write-Output "MODEL=$Model SCENE=$Scene RUN=$Run JOB=$Job"

Record that exact host, model, scene, run ID and full job path in your session. Restore the exact variables in each new PowerShell call; they may not persist. Do NOT rerun allocation for subsequent stages. On reconnect verify the same absolute path and your own job state before resuming. If ownership is unclear, stop and ask. Never use a guessed path, global temporary directory, shared output name or broad process search/kill.

2. CHECK RESOURCES. Expected hardware: four RTX 4090 cards (24 GB per card). Check before every stage. Pin ONE available GPU by its physical index. If none is free, wait or report the blockage. Do not evict another job. These checks are not a reservation.

ssh $Remote "nvidia-smi --query-gpu=index,name,memory.used,memory.total,utilization.gpu --format=csv,noheader && df -h '$Job'"

3. BUILD AND RENDER. Write the required Python script in the current Windows workspace. Upload only your own script. Blender 5.2.6 headless uses --background --factory-startup --python-exit-code 1. At startup enable OPTIX explicitly; never silently fall back to CPU:

  import bpy
  prefs = bpy.context.preferences.addons['cycles'].preferences
  prefs.compute_device_type = 'OPTIX'
  prefs.refresh_devices()
  for d in prefs.devices:
      d.use = (d.type == 'OPTIX')
  if not any(d.use and d.type == 'OPTIX' for d in prefs.devices):
      raise RuntimeError('No enabled OPTIX device on assigned GPU')
  sc = bpy.context.scene
  sc.render.engine = 'CYCLES'
  sc.cycles.device = 'GPU'

Set $Gpu to the chosen index. Use these PowerShell commands, matching the script’s required filename and stage flags. Implement --out as the exact directory for that stage. Every remote render must first change into the verified $Job. Check exit status after each command. Keep all previews, logs, frames, temporary data and output under $Job.

if (-not $Job -or -not $Model -or -not $Scene -or -not $Remote -or $Run -notmatch '^[a-f0-9]{32}$' -or $Job -cne "/root/work/$Model/$Scene-$Run") { throw 'Restore the verified run variables first' }
if ([string]$Gpu -notmatch '^[0-9]+$') { throw 'Select an available GPU first' }
scp "./$Scene.py" "${Remote}:$Job/$Scene.py"
if ($LASTEXITCODE -ne 0) { throw 'Upload failed' }
ssh $Remote "cd '$Job' && test x`$(pwd -P) = x'$Job' && TMPDIR='$Job/tmp' CUDA_VISIBLE_DEVICES=$Gpu blender-headless --python '$Job/$Scene.py' -- --stage preview --out '$Job/previews'"
if ($LASTEXITCODE -ne 0) { throw 'Preview failed' }

Inspect the actual preview, then repeat for --stage verify with --out '$Job/verify', then --stage final with --out '$Job/final'. Inspect the verification render before starting final. Keep previews on the server. If a viewer needs a local copy, use a temporary inspection subfolder within this run’s isolated workspace only, never a shared temp folder; do not deliver preview files. Keep lossless working frames in $Job/frames. Use Blender FFmpeg or encode the lossless frames with /usr/bin/ffmpeg. The container has limited disk space: check available space before committing to a frame sequence.

4. VERIFY AND DELIVER. Confirm the intended duration, frame count, resolution, audio, and loop playback. The final remote movie must be $Job/final/$Scene.mp4. For delivery, download only that finished movie, retaining your local Python source. Never overwrite an unrelated file.

if (Test-Path -LiteralPath "./$Scene.mp4") { throw 'Local movie already exists; check ownership first' }
scp "${Remote}:$Job/final/$Scene.mp4" .
if ($LASTEXITCODE -ne 0) { throw 'Final transfer failed' }
ssh $Remote "cd '$Job' && sha256sum 'final/$Scene.mp4'"
Get-FileHash -Algorithm SHA256 -LiteralPath "./$Scene.mp4"

Compare the hashes. Report the exact remote job path, GPU, local deliverables and checks. On a mismatch preserve the original and report failure. Only clean up your own disposable frame sequence after verified transfer and playback, and only if authorised. Never delete another agent's files, reboot, stop or destroy the host, change services or stop processes you cannot prove are yours.