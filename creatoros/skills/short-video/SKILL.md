---
name: short-video
description: "Makes a simple 30-60 s vertical (9:16) talking video of your HeyGen avatar with bold word-by-word burned-in captions: picks a topic from your topic bank (rotating your content pillars), writes the script with Gemini, renders your avatar on HeyGen, adds Hormozi-style captions, and can upload and post it through Creator OS. Use for a quick avatar Reel, Short or TikTok from a topic. Not for cloning a source video or editing your own camera footage."
metadata:
  version: "1"
  group: "Editing"
  title: "Simple Captioned Short"
  beta: "true"
---

# Simple Captioned Short

This is a Creator OS skill. Its full playbook loads from your Creator OS account, so it's always the current version:

1. Call the Creator OS MCP tool `skills_get` with `name: "short-video"`.
2. Follow the playbook it returns, step by step, with the Creator OS tools.

The full skill comes with any Creator OS plan, including the free trial. If `skills_get` answers that it's locked,
tell the user to start a trial at https://www.creatoros.ca/subscribe (or sign in), then try again.
