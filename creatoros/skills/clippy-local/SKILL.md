---
name: clippy-local
description: Run Clippy, the Creator OS clipper, on your own machine with your own Claude doing the thinking. Download a stream, podcast or video, transcribe it locally, pick the best moments yourself, render captioned vertical clips (speaker tracking, split screens, TikTok-style hook box, word-by-word captions, dead air cut) with the same engine Creator OS runs, review them, then upload them to Creator OS so an autopilot's pages post them (and submit them to its Content Rewards campaign). No AI key and no server AI cost. Use when the user wants to clip a video locally, clip with their own Claude Code plan, or render clips on their machine.
metadata:
  version: "1"
  group: "Clippy"
  title: "Clip on Your Computer"
---

# Clip on Your Computer

This is a Creator OS skill. Its full playbook loads from your Creator OS account, so it's always the current version:

1. Call the Creator OS MCP tool `skills_get` with `name: "clippy-local"`.
2. Follow the playbook it returns, step by step, with the Creator OS tools.

The full skill comes with any Creator OS plan, including the free trial. If `skills_get` answers that it's locked,
tell the user to start a trial at https://www.creatoros.ca/subscribe (or sign in), then try again.
