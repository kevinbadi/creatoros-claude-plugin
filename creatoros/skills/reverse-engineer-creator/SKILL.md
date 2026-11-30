---
name: reverse-engineer-creator
description: "Study one creator's best videos and return their formula: the formats they repeat, their hooks with examples, pacing and edit, on-screen text, captions and what to avoid. Use when the user names a creator and says reverse engineer them, what's their formula, why does this account keep going viral, or study @handle. Ends with a playbook built from that creator's top videos, with the evidence."
metadata:
  version: "1"
  group: "Scrolly"
  title: "Reverse Engineer a Creator"
  beta: "true"
---

# Reverse Engineer a Creator

This is a Creator OS skill. Its full playbook loads from your Creator OS account, so it's always the current version:

1. Call the Creator OS MCP tool `skills_get` with `name: "reverse-engineer-creator"`.
2. Follow the playbook it returns, step by step, with the Creator OS tools.

The full skill comes with any Creator OS plan, including the free trial. If `skills_get` answers that it's locked,
tell the user to start a trial at https://www.creatoros.ca/subscribe (or sign in), then try again.
