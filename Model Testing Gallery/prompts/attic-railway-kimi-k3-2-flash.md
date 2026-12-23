You have a shared remote Blender render box for this job — a rented Vast.ai GPU instance reached over Tailscale. Use it for every render: test renders, previews and the final video.

SSH (passwordless, your key is already installed):
  ssh root@100.89.94.11

It is shared with other agents. Work only in your own directory on the box — create /root/work/<your-session-name>/ first. Never delete other agents' files, never reboot the instance, and never stop or delete the Vast instance.

Blender 5.2.6 headless is installed as:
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

The GPU is one RTX 5090, shared by all agents. Check free VRAM before a big render:
  ssh root@100.89.94.11 'nvidia-smi --query-gpu=memory.used,memory.total --format=csv,noheader'

Test renders and previews:
- Render them into /root/work/<your dir>/previews/ and KEEP THEM ON THE VM.
- You may fetch a preview to a local temp file to look at it, but do not copy previews into your Windows workspace.
- Check your test preview image before starting a final render.

Final video:
- Render the final video to /root/work/<your dir>/final/<name>.mp4 on the VM. Use Blender's FFMPEG output or PNG frames + /usr/bin/ffmpeg (ffmpeg is installed).
- Disk is 100 GB shared with the other agents — delete frame sequences you no longer need after the mp4 is written.
- Copy ONLY the finished video back to your workspace on this Windows PC. Run this from your current working directory:
  scp root@100.89.94.11:/root/work/<your dir>/final/<name>.mp4 .