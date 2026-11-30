---
name: clip-a-stream
description: "Clip one stream, podcast or video into edited vertical clips with Clippy: find the creator on Twitch, Kick or YouTube, pick a past stream, start a run with the clip count, length and caption design, watch it finish, review the scored clips and post the good ones on the user's go. Use when the user says clip this stream, make clips from this VOD, turn this podcast into shorts, clip Kai Cenat's last stream, or find the best moments in this video."
metadata:
  version: "1"
  group: "Clippy"
  title: "Clip a Stream"
---

# Clip a Stream

This is a Creator OS skill. Its full playbook loads from your Creator OS account, so it's always the current version:

1. Call the Creator OS MCP tool `skills_get` with `name: "clip-a-stream"`.
2. Follow the playbook it returns, step by step, with the Creator OS tools.

The full skill comes with any Creator OS plan, including the free trial. If `skills_get` answers that it's locked,
tell the user to start a trial at https://www.creatoros.ca/subscribe (or sign in), then try again.
