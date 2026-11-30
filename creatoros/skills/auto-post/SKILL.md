---
name: auto-post
description: "Posty end to end: hand over a finished video and Creator OS transcribes it, writes each network's caption in the brand voice, paints a cover, renders a version per network, books the next free posting slot and schedules it to every connected video account, with an optional comment-to-DM link, Trial Reel and virality gate. Use when the user says post this video, auto post, schedule my video, upload and post everywhere, or find me a slot. Also checks progress and retries, releases or deletes. Ends with the post booked and its slot confirmed."
metadata:
  version: "1"
  group: "Posty"
  title: "Auto Upload + Slots"
---

# Auto Upload + Slots

This is a Creator OS skill. Its full playbook loads from your Creator OS account, so it's always the current version:

1. Call the Creator OS MCP tool `skills_get` with `name: "auto-post"`.
2. Follow the playbook it returns, step by step, with the Creator OS tools.

The full skill comes with any Creator OS plan, including the free trial. If `skills_get` answers that it's locked,
tell the user to start a trial at https://www.creatoros.ca/subscribe (or sign in), then try again.
