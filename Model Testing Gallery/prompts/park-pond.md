# Park Pond

Create a quiet corner of a neighbourhood park in late spring. A curved path runs between a small pond and a row of mature trees. The bright patch in the middle of the pond is a reflection of the opening in the canopy. The scene should feel complete with a bench, a pair of ducks and a little wind.

Build this as a **photorealistic, full-size Blender fly-through** in one continuous, seamless shot. Keep the footprint small and the architecture at real scale. **No people anywhere.** Keep views through glass, reflections, vehicles, posters and screens free of human figures, faces and silhouettes. Keep voices and announcements out of the soundtrack.

## One corner of the park

Shape the water into a loose oval with a shallow reedy pocket at one side. Let an old willow hang over that pocket, its main limbs visible through curtains of finer branches. Across the pond, two broad crowns overlap a dark hedge. A chimney and a short length of garden fence above the hedge are enough to suggest the houses beyond.

Keep the near shore open. Set a timber bench with cast iron ends on a level paved recess, facing the water. Give the seat a slightly polished front edge and darken the slab just below the feet. The gravel path forks around an island of grass with a single plane tree. Both arms are wide enough to walk comfortably. Let the ground rise gently beyond them so the rest of the park is hidden.

At the path edge blend compacted grit into a thin worn strip and then mown grass. Pick out a few daisies in the sun. Concentrate longer blades and broken stalks at the wet margin. Use the wider grass and shadow shapes to carry the lawn from a distance.

## The pond

Build **one fixed, connected water mesh** extending under the entire irregular bank. Keep a continuous surface even in the reed pocket. Let the shallows show a brown silt bed under clear green reflections. Ripple the reflected canopy with low, travelling waves that soften near the reeds. The wind brushes the willow and the water in the same direction.

A pair of mallards can follow offset, gently curving loops through the open part of the pond. Give them low bodies seated in the surface and a little head movement. Keep them facing forwards, clear of one another, the bank and the hanging willow. Derive fine V-shaped wakes from their actual tracks on the water mesh. Allow the surface to settle behind them. Preserve generous patches of calm reflection.

## Camera

Let the path around the plane tree suggest an easy circuit, with a view across the pond whenever there is a gap beneath the branches. Stay on the dry side. The ducks can pass through the view on their own.

Choose the exact line to suit the finished space. Glide at a comfortable walking height with a steady horizon and zero roll. Steer mainly by turning left or right. Keep the lens close to level, with **30° up or down from horizontal as the limit**. Use a natural perspective, steady focal length and soft curves. Keep the camera and its near clipping plane clear of the surroundings. Join the route smoothly in position, orientation and velocity, without a cut, pause or reversal.

## Sound and motion

Use the soft splash of paddling close to the bank, air moving in the broad leaves and distant birds behind the hedge. Leave plenty of silence between a few warm, rounded keyboard notes.

Synthesise the ambience, effects and a quiet original instrumental score in Python at 48 kHz stereo. Let the environment lead. Drive all movement and sound from one repeating cycle, with fixed seeds, smooth changes of direction and continuous sound tails at the join. Keep contacts grounded and test moving parts for intersections. Omit the duplicate endpoint.

## Headless build

Write one self-contained `park-pond.py` using Python and Blender’s `bpy` API. Generate everything offline, including geometry, signs, surface maps, sky and sound. No downloaded assets, imported models, stock images, HDRIs, recordings, add-ons or manual setup. Use metres, Cycles, physically based materials, AgX and stable exposure. Keep the image clean of overlays.

Support `preview`, `verify` and `final` through the same command, changing only the value after `--stage`. Rebuild the same seeded scene in each run and separate outputs by stage.

```sh
blender --background --factory-startup --python-exit-code 1 --python park-pond.py -- --stage preview --out ./park-pond-renders
```

## Strict visual checks and delivery

Run in order. Inspect actual renders, correct faults and repeat affected checks before proceeding. Report any unverified work honestly.

- **Preview at 360p · 640 × 360.** Review the whole glide for proportions, geometry, object placement, camera angles, clearance and missing components. Check the path really fits around the tree, the bench sits flat and the pond edge stays closed through the reeds.
- **Verify at 720p · 1280 × 720.** Inspect materials, textures, lighting, shadows and fine detail in motion at native size. Use final shading and colour management with 64–128 Cycles samples as a starting point. Watch the ducks from the side for waterline contact and wake direction. Check for flickering leaves, repeating grass patches or a dark seam between bank and water.
- **Finish at 1080p · 1920 × 1080.** Render natively in Cycles with adaptive sampling. Start with a 256-sample ceiling and a noise threshold near 0.01, adjusting for the verified moving image. Save a lossless sequence and encode a **60-second seamless film at 24 fps** with stereo sound. Reopen the export and play it across the join to check for a hitch, lighting change or audio click. Deliver `park-pond.py` and `park-pond.mp4`.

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