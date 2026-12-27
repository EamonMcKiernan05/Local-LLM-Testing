# Orbital Space Station

Inside a small orbital docking gallery, the blue curve of Earth fills a bank of thick windows. A great silver habitat ring rotates just beyond the glass. Sunlight reflected by its passing panels sweeps across the floor, picks out a row of silver cargo cases and disappears into the grooves of a closed docking hatch.

Create a **photorealistic Blender fly-through** of this compact place at full scale. **No people anywhere.** Exclude human faces and figures even in silhouettes, reflections, portraits, signs, screens and distant windows. Leave voices out of the soundtrack. Build enough of the world beyond the route to support every visible sightline, shadow and reflection.

## A still hub inside a turning station

Keep the camera in one pressurised observation gallery wrapped around a fixed cylindrical service core. A shallow curve in the outer wall gives the gallery a series of window bays. On the inner side a shorter passage behind the core meets the gallery at both ends. Give it generous rounded corners and open connecting arches. Use a consistent floor direction throughout this non-rotating part of the station, even in weightlessness.

- **Window bays.** Build deep, tapered recesses into the pressure shell. Fit rounded rectangular panes with separate inner scratch shields, dark seals, recessed latches and a narrow band of thermal insulation just visible at the edges. Offset the handrails below sill level so the planet remains visible. Put a couple of faint cleaning arcs on the inner shields where the sunlight can find them.
- **Docking collar.** Face one end of the core with a sealed circular hatch. Show concentric locking dogs, a mechanical indicator aligned with a painted shut mark, a small inspection port and a ring of bolts set in reinforced ribs. Run a yellow line along the deck towards the threshold. Stop it cleanly at the seal.
- **Cargo recess.** Secure several aluminium transit cases in indexed tracks. Model recessed handles, corner protectors, webbing drawn tight over the top and buckles attached to deck anchors. Lock a small uncrewed cargo sled into the adjacent rail. Give one case a plain blue band repeated on a schematic of the dock.
- **Inner passage.** Fit pale quilted wall blankets between equipment racks. Show coolant lines entering labelled manifolds, a closed mesh tool pouch, hinged access panels and a compact status display with a plan of the ring. Keep every object fixed or tethered. Reserve generous stretches of plain panelling around the hardware.

## A moving stripe of sunlight

Build the outside of the station in three dimensions. Continue the stationary hub to a visible bearing assembly. Attach the rotating spokes and the habitat rim to the moving part of that bearing. Fit the rim with broad brushed-metal radiator shields and bands of dark glass. Keep a clear physical gap between the rotating assembly and the fixed gallery.

Build identical sectors around the rim. Advance by a whole number of sectors per loop so the visible rotation closes smoothly at a believable speed. Keep the unique markings on the stationary hub. Set a distant sun at a grazing angle. Give the panels a slight cant so a broad reflection actually reaches the glazing. Fold the moving stripe around cases and raised deck rails, softening its edge as the rougher panel passes. Keep the gallery fixed as the ring turns.

Build Earth from a procedural sphere with blue ocean, broken cloud systems, a soft terminator and a thin luminous atmospheric edge. Keep it stable relative to the station over the shot. Let its blue light fill the shaded surfaces. Keep deep space black at this exposure and the inner window reflections faint.

## Camera

Drift around the stationary core with the floor as a steady visual reference. A shallow turn across the window bays can show the near rails, rotating rim and distant Earth moving at different apparent speeds. Keep clear of the glass and the sealed docking hatch.

Choose the route freely within the space. Make one unbroken circuit near standing eye height. Keep a steady focal length, a level horizon and zero roll. Steer mostly left and right, keeping pitch close to level and never exceeding **30° up or down from horizontal**. Keep the camera and its near clipping plane clear of every surface throughout the glide. Match position, direction and velocity across the join so the camera glides straight into another pass.

## Sound and motion

Use the close sound of ventilation, a quiet electronics fan and a faint bearing vibration conducted through the hub. The exterior stays silent. Build a spacious original score from slowly changing glassy harmonics and a warm low pulse.

Synthesise original instrumental music, ambience and effects in Python at 48 kHz stereo. Keep the environment audible above the music. Derive all movement and sound from a shared repeating cycle. Preserve momentum, light, shadows and audio tails across the join. Use fixed seeds, check the full sweep of moving parts for collisions and omit the duplicate endpoint.

## Headless build

Write one self-contained `orbital-space-station.py` using Python and Blender’s `bpy` API. Generate everything offline, including geometry, signs, surface maps, sky and sound. No downloaded assets, imported models, stock images, HDRIs, recordings, add-ons or manual setup. Use metres, Cycles, physically based materials, AgX and stable exposure. Keep titles and overlays out of the picture.

Use the command below for the preview. Implement `--stage verify` and `--stage final` in the same script. Each invocation must regenerate the same seeded scene and write to its own stage directory.

```sh
blender --background --factory-startup --python-exit-code 1 --python orbital-space-station.py -- --stage preview --out ./orbital-space-station-renders
```

## Strict visual checks and delivery

Run the stages in order. Inspect the actual renders, fix any visible faults and repeat the affected checks before advancing. State which results you could inspect.

- **Preview at 360p · 640 × 360.** Review the whole glide for proportions, geometry, object placement, camera angles, clearance and missing components. Check that the ring clears the stationary hub, the gallery reconnects behind the core and the hatch and cargo anchors are properly seated. Keep the Earth visible from a level viewpoint.
- **Verify at 720p · 1280 × 720.** Inspect materials, textures, lighting, shadows and fine detail in motion at native size. Use final shading and colour management with 64–128 Cycles samples as a starting point. Trace the stripe of light from a turning panel across the window recess and onto the cases. Check for doubled planet edges, clipped cloud highlights and a visible jump between repeating sectors.
- **Finish at 1080p · 1920 × 1080.** Render natively in Cycles with adaptive sampling. Start with a 256-sample ceiling and a noise threshold near 0.01, adjusting for the verified moving image. Save a lossless sequence and encode a **60-second seamless film at 24 fps** with stereo sound. Reopen the export and play it across the join to check for a hitch, lighting change or audio click. Deliver `orbital-space-station.py` and `orbital-space-station.mp4`.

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