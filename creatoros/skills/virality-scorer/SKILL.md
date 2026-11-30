---
name: virality-scorer
description: "Score any short video out of 100 for how likely it is to travel with the Creator OS Virality agent: a Clippy clip, an upload, or a TikTok / Reels / Shorts / X link, with a breakdown, a verdict (post, fix first, skip), the fixes and 3 better hooks, then turn the fixes into a re-edit. Use when the user says virality score, will this go viral, score my video, rate this clip, is this ready to post, or /virality."
metadata:
  version: "1"
  group: "Clippy"
  title: "Virality Scorer"
---

# Virality Scorer

This is a Creator OS skill. Its full playbook loads from your Creator OS account, so it's always the current version:

1. Call the Creator OS MCP tool `skills_get` with `name: "virality-scorer"`.
2. Follow the playbook it returns, step by step, with the Creator OS tools.

The full skill comes with any Creator OS plan, including the free trial. If `skills_get` answers that it's locked,
tell the user to start a trial at https://www.creatoros.ca/subscribe (or sign in), then try again.
