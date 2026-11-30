---
name: auto-captions
description: "Write a caption for every network from a video, in the brand's voice: what is said in the video plus Smarty's brand memory (voice, offers, keywords, rules), fitted to each network's limits (X 280, Threads 500, hashtag caps, YouTube title, link in bio where links don't work). Use when the user asks for captions, a caption for this video, hashtags, a YouTube title, or copy for TikTok, Reels, Shorts, X, LinkedIn. Shows the captions for review and nothing is posted; then hands off to schedule-post or auto-post."
metadata:
  version: "1"
  group: "Posty"
  title: "Auto Captions"
---

# Auto Captions

This is a Creator OS skill. Its full playbook loads from your Creator OS account, so it's always the current version:

1. Call the Creator OS MCP tool `skills_get` with `name: "auto-captions"`.
2. Follow the playbook it returns, step by step, with the Creator OS tools.

The full skill comes with any Creator OS plan, including the free trial. If `skills_get` answers that it's locked,
tell the user to start a trial at https://www.creatoros.ca/subscribe (or sign in), then try again.
