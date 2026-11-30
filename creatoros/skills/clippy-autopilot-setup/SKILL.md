---
name: clippy-autopilot-setup
description: "Set up a Clippy autopilot step by step: pick the creators it watches on Twitch, Kick or YouTube, the pages it posts to, the posting bar, the editing template and design, where to start from, Trial Reels and a comment-to-DM funnel, then change, pause or delete it later. Use when the user says put Clippy on autopilot, clip this streamer automatically, post the best clips for me, set up a clip page, or change my autopilot."
metadata:
  version: "1"
  group: "Clippy"
  title: "Clippy Autopilot Setup"
---

# Clippy Autopilot Setup

This is a Creator OS skill. Its full playbook loads from your Creator OS account, so it's always the current version:

1. Call the Creator OS MCP tool `skills_get` with `name: "clippy-autopilot-setup"`.
2. Follow the playbook it returns, step by step, with the Creator OS tools.

The full skill comes with any Creator OS plan, including the free trial. If `skills_get` answers that it's locked,
tell the user to start a trial at https://www.creatoros.ca/subscribe (or sign in), then try again.
