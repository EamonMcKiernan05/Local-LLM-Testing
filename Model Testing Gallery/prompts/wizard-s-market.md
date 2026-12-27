# Wizard’s Market

Build a little medieval market square at blue hour, just after the stalls have closed. The town sells weather. In the open window of the weather merchant, a thunderhead no bigger than a loaf turns inside a glass bell. A brush of lightning reveals the rain trapped beneath it and throws the shadows of the window bars across the cobbles.

Create a **photorealistic Blender fly-through** of this compact place at full scale. **No people anywhere.** Exclude human faces and figures even in silhouettes, reflections, portraits, signs, screens and distant windows. Leave voices out of the soundtrack. Build enough of the world beyond the route to support every visible sightline, shadow and reflection.

## The square

Set three narrow gables around a wedge of paving with one covered market stall in the middle. A stone arch at the narrow end leads under an inn. A rising lane at the other disappears between overhanging storeys. Use crooked rooflines, real timber joints, deep plaster infill and a little sag in the ridge of the oldest house. Let a slim strip of deep blue sky and a chimney pot show between the eaves.

Give each trade a different way to recognise it from across the square. Keep the magic concentrated where it can be seen at eye height.

- **Weather merchant.** Use a brass hanging sign in the shape of a pierced cloud. Fit a bowed wooden display window with small leaded side lights and a clear central pane crossed at its edges by slender brass security bars. Stand the storm bell on a turned oak plinth inside it. A smaller jar holds a slow coil of mist. At the back of the shop, stack empty bottle racks, rolls of waxed cloth, a tiny balance and stoppers sorted into trays. Hang an open pair of padded tongs beside the display.
- **Candle maker.** Put a gold taper above a shallow door, a pair of iron dipping rails in the recess and bundles of beeswax candles on a folded-down shutter. Use a few thumb dents, fused wick ends and a skin of wax on the lip of a copper pot. Close the other shutters. Warm light comes through a heart-shaped cutout and the cracks between boards.
- **Map seller.** Set a long, low case beneath a painted compass rose. Show a partly unrolled town plan pinned at its corners, a leather folio with buckle straps and a rack of capped scroll tubes. Draw the triangular market and its arch on the plan. Put a small brass wind vane on the shop corner.
- **Central stall.** Peg a striped canvas roof over a counter on trestles. Pack away most of the stock, leaving a locked chest, a scale hook and paper-wrapped bundles tied with cord. Let a stripe in the cloth pick up the same blue as the merchant’s apron of painted timber.

## A storm under glass

Model a thick clear rim, a fine highlight on the dome and a dark gasket against the oak. Confine the little cloud to a bounded volume with a churning underside and lighter top. Keep clear air between it and the glass. A few fine silver streaks condense beneath it and dissolve into mist above the base. Form a branching discharge inside the cloud and soften its light through the vapour. Let the glow swell and recede gently, with no rapid flashing.

Use cool sky fill and a handful of shielded amber lamps. Preserve the warm shop interiors when the storm lights the opposite plaster. Keep the slate, cobbles and old oak tactile. The only movement outdoors is a faint tug on the stall cover and a small correction of the vane in the same breeze.

## Camera

Take whichever side of the packed stall gives the clearest view into the weather merchant’s window. Let the canopy edge hide and reveal the glass bell on a relaxed circuit through the square. Give the lightning enough space to be seen on the surrounding walls.

Choose the route freely within the space. Make one unbroken circuit near standing eye height. Keep a steady focal length, a level horizon and zero roll. Steer mostly left and right, keeping pitch close to level and never exceeding **30° up or down from horizontal**. Keep the camera and its near clipping plane clear of every surface throughout the glide. Match position, direction and velocity across the join so the camera glides straight into another pass.

## Sound and motion

Make the little storm sound like a low rumble inside thick glass. Set a quiet brass rattle near the vane and a warm crackle behind the candle maker’s shutters. For the music, combine gently struck glass tones with a slow viola line.

Synthesise original instrumental music, ambience and effects in Python at 48 kHz stereo. Keep the environment audible above the music. Derive all movement and sound from a shared repeating cycle. Preserve momentum, light, shadows and audio tails across the join. Use fixed seeds, check the full sweep of moving parts for collisions and omit the duplicate endpoint.

## Headless build

Write one self-contained `wizards-market.py` using Python and Blender’s `bpy` API. Generate everything offline, including geometry, signs, surface maps, sky and sound. No downloaded assets, imported models, stock images, HDRIs, recordings, add-ons or manual setup. Use metres, Cycles, physically based materials, AgX and stable exposure. Keep titles and overlays out of the picture.

Use the command below for the preview. Implement `--stage verify` and `--stage final` in the same script. Each invocation must regenerate the same seeded scene and write to its own stage directory.

```sh
blender --background --factory-startup --python-exit-code 1 --python wizards-market.py -- --stage preview --out ./wizards-market-renders
```

## Strict visual checks and delivery

Run the stages in order. Inspect the actual renders, fix any visible faults and repeat the affected checks before advancing. State which results you could inspect.

- **Preview at 360p · 640 × 360.** Review the whole glide for proportions, geometry, object placement, camera angles, clearance and missing components. Check the sightline to the bell, the relative size of the jars and the clearance beneath the signs and canvas. The market should read as a real square even with the magic dimmed.
- **Verify at 720p · 1280 × 720.** Inspect materials, textures, lighting, shadows and fine detail in motion at native size. Use final shading and colour management with 64–128 Cycles samples as a starting point. Inspect the cloud boundary against the curved glass, the join at the plinth and the moving bar shadows. Retain the thin rain streaks without turning the whole shopfront white.
- **Finish at 1080p · 1920 × 1080.** Render natively in Cycles with adaptive sampling. Start with a 256-sample ceiling and a noise threshold near 0.01, adjusting for the verified moving image. Save a lossless sequence and encode a **60-second seamless film at 24 fps** with stereo sound. Reopen the export and play it across the join to check for a hitch, lighting change or audio click. Deliver `wizards-market.py` and `wizards-market.mp4`.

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