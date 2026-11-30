---
name: trial-reel
description: "Post an Instagram Reel as a Trial Reel, shown to non-followers first, so the owner can test a video without it landing on their followers' feeds. Use when the user says trial reel, test a reel, post to non-followers, or try a video without risking the account. Explains manual vs auto sharing and the 200+ follower rule, uploads the video, posts or schedules it after a yes, and confirms it. Offers autoblast to post winners elsewhere."
metadata:
  version: "1"
  group: "Posty"
  title: "Trial Reels"
---

# Trial Reels

This is a Creator OS skill. Its full playbook loads from your Creator OS account, so it's always the current version:

1. Call the Creator OS MCP tool `skills_get` with `name: "trial-reel"`.
2. Follow the playbook it returns, step by step, with the Creator OS tools.

The full skill comes with any Creator OS plan, including the free trial. If `skills_get` answers that it's locked,
tell the user to start a trial at https://www.creatoros.ca/subscribe (or sign in), then try again.
