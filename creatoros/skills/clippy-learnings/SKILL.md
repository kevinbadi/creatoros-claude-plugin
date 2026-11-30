---
name: clippy-learnings
description: "Read and steer what a Clippy autopilot learned from its posted clips and your ratings: the summary, what to do more of, what to avoid and the hooks that worked, then teach it with thumbs up / down and notes. Use when the user says what has Clippy learned, why is it picking these clips, teach my clipper, it keeps posting boring clips, or rate my clips."
metadata:
  version: "1"
  group: "Clippy"
  title: "What Clippy Learned"
---

# What Clippy Learned

This is a Creator OS skill. Its full playbook loads from your Creator OS account, so it's always the current version:

1. Call the Creator OS MCP tool `skills_get` with `name: "clippy-learnings"`.
2. Follow the playbook it returns, step by step, with the Creator OS tools.

The full skill comes with any Creator OS plan, including the free trial. If `skills_get` answers that it's locked,
tell the user to start a trial at https://www.creatoros.ca/subscribe (or sign in), then try again.
