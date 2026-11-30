---
name: shorts-creatorclaw
description: "Folder-to-socials blaster: drop finished short videos into a watch folder and this uploads each one to Creator OS, writes per-platform captions with Gemini (comment-keyword CTA first line, YouTube title) and posts or schedules it to every connected social, once per file. Use when you want to publish a folder of finished shorts, blast shorts to all platforms, or run a watch-folder posting job."
metadata:
  version: "1"
  group: "Editing"
  title: "Auto Shorts (CreatorClaw)"
  beta: "true"
---

# Auto Shorts (CreatorClaw)

This is a Creator OS skill. Its full playbook loads from your Creator OS account, so it's always the current version:

1. Call the Creator OS MCP tool `skills_get` with `name: "shorts-creatorclaw"`.
2. Follow the playbook it returns, step by step, with the Creator OS tools.

The full skill comes with any Creator OS plan, including the free trial. If `skills_get` answers that it's locked,
tell the user to start a trial at https://www.creatoros.ca/subscribe (or sign in), then try again.
