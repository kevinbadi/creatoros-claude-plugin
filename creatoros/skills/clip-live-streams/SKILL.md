---
name: clip-live-streams
description: "Clip a Twitch streamer while they are still live: a Clippy autopilot watches the channel and clips the stream window by window as it is recorded, then the last part when it ends, and posts the winners. Use when the user says clip this streamer live, clip while they stream, clip launch day as it happens, or why hasn't my live stream been clipped yet."
metadata:
  version: "1"
  group: "Clippy"
  title: "Clip Live Streams"
---

# Clip Live Streams

This is a Creator OS skill. Its full playbook loads from your Creator OS account, so it's always the current version:

1. Call the Creator OS MCP tool `skills_get` with `name: "clip-live-streams"`.
2. Follow the playbook it returns, step by step, with the Creator OS tools.

The full skill comes with any Creator OS plan, including the free trial. If `skills_get` answers that it's locked,
tell the user to start a trial at https://www.creatoros.ca/subscribe (or sign in), then try again.
