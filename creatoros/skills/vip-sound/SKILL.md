---
name: vip-sound
description: "Keeps a local library of trending sounds: drop a TikTok, Reels or Shorts link and it downloads the audio, marks it as a VIP sound for the next few days so it rides the top of your sound queue, and tells every edit which sound to use next. Use when you share a video link and want its sound used or prioritized ('use this sound', 'VIP this', or a bare TikTok / Reel link in a sounds context), or when an edit needs its next music bed."
metadata:
  version: "1"
  group: "Editing"
  title: "Trending Sound Picker"
  beta: "true"
---

# Trending Sound Picker

This is a Creator OS skill. Its full playbook loads from your Creator OS account, so it's always the current version:

1. Call the Creator OS MCP tool `skills_get` with `name: "vip-sound"`.
2. Follow the playbook it returns, step by step, with the Creator OS tools.

The full skill comes with any Creator OS plan, including the free trial. If `skills_get` answers that it's locked,
tell the user to start a trial at https://www.creatoros.ca/subscribe (or sign in), then try again.
