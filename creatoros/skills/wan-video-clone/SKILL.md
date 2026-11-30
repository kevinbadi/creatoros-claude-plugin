---
name: wan-video-clone
description: "Recreates a video with a different on-screen character: swaps your character (from a reference image) into the first frame with Nano Banana Pro, optionally converts the voice to your character's voice sample with ChatterboxHD, then runs WAN 2.2 animate/replace chunk by chunk and stitches the result, all on your own fal.ai key. Use to recreate one of your videos played by your AI character or another look you own. Slow (about 20 min per 30 s chunk) and paid per step."
metadata:
  version: "1"
  group: "Editing"
  title: "Recreate a Clip (Wan)"
  beta: "true"
---

# Recreate a Clip (Wan)

This is a Creator OS skill. Its full playbook loads from your Creator OS account, so it's always the current version:

1. Call the Creator OS MCP tool `skills_get` with `name: "wan-video-clone"`.
2. Follow the playbook it returns, step by step, with the Creator OS tools.

The full skill comes with any Creator OS plan, including the free trial. If `skills_get` answers that it's locked,
tell the user to start a trial at https://www.creatoros.ca/subscribe (or sign in), then try again.
