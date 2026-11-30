---
name: track-any-post
description: "Follow the real numbers of any public post, even one the user didn't publish: a collab, a creator they paid, a competitor's viral post. Opens a tracking window that reads views, likes, comments and shares straight from the network over days, then reports the curve. Use when the user says track this post, how is this creator's post doing, did the collab deliver, or watch a competitor's post."
metadata:
  version: "1"
  group: "Statsy"
  title: "Track Any Post"
  beta: "true"
---

# Track Any Post

This is a Creator OS skill. Its full playbook loads from your Creator OS account, so it's always the current version:

1. Call the Creator OS MCP tool `skills_get` with `name: "track-any-post"`.
2. Follow the playbook it returns, step by step, with the Creator OS tools.

The full skill comes with any Creator OS plan, including the free trial. If `skills_get` answers that it's locked,
tell the user to start a trial at https://www.creatoros.ca/subscribe (or sign in), then try again.
