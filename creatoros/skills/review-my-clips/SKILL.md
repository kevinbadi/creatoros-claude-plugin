---
name: review-my-clips
description: "Go through Clippy's finished clips with the user: list the ready ones by score, look at each clip's hook, transcript and virality report, decide keep, fix, post or discard, give thumbs up or down with a reason so the autopilot learns, and post the keepers on the user's go. Use when the user says review my clips, which clips are good, go through what Clippy made, clean up my clips, or rate these clips."
metadata:
  version: "1"
  group: "Clippy"
  title: "Review My Clips"
---

# Review My Clips

This is a Creator OS skill. Its full playbook loads from your Creator OS account, so it's always the current version:

1. Call the Creator OS MCP tool `skills_get` with `name: "review-my-clips"`.
2. Follow the playbook it returns, step by step, with the Creator OS tools.

The full skill comes with any Creator OS plan, including the free trial. If `skills_get` answers that it's locked,
tell the user to start a trial at https://www.creatoros.ca/subscribe (or sign in), then try again.
