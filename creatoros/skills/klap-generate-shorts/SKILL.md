---
name: klap-generate-shorts
description: "Chop a long YouTube video (or any video URL) into vertical shorts on your own Klap account: submit, wait for Klap's AI edit, export every short with its virality score and ready captions, download them and write a manifest. Use when you want quick auto-clipped shorts from a long video, to chop a video into shorts, or to use Klap for clipping."
metadata:
  version: "1"
  group: "Editing"
  title: "Auto-Clip Long Video (Klap)"
  beta: "true"
---

# Auto-Clip Long Video (Klap)

This is a Creator OS skill. Its full playbook loads from your Creator OS account, so it's always the current version:

1. Call the Creator OS MCP tool `skills_get` with `name: "klap-generate-shorts"`.
2. Follow the playbook it returns, step by step, with the Creator OS tools.

The full skill comes with any Creator OS plan, including the free trial. If `skills_get` answers that it's locked,
tell the user to start a trial at https://www.creatoros.ca/subscribe (or sign in), then try again.
