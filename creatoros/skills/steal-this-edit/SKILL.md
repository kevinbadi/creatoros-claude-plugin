---
name: steal-this-edit
description: "Rebuild one video's editing style as a SKILL.md (cuts and pacing, captions, zooms, b-roll, on-screen text, sound) from Scrolly's breakdown of it, then give it to a Clippy agent so its clips are edited that way. Use when the user says steal this edit, edit my clips like this, copy this style, or give this edit to Clippy. Ends with the SKILL.md (ready to download) and, on a yes, the style added to the chosen Clippy agent."
metadata:
  version: "1"
  group: "Scrolly"
  title: "Steal This Edit"
  beta: "true"
---

# Steal This Edit

This is a Creator OS skill. Its full playbook loads from your Creator OS account, so it's always the current version:

1. Call the Creator OS MCP tool `skills_get` with `name: "steal-this-edit"`.
2. Follow the playbook it returns, step by step, with the Creator OS tools.

The full skill comes with any Creator OS plan, including the free trial. If `skills_get` answers that it's locked,
tell the user to start a trial at https://www.creatoros.ca/subscribe (or sign in), then try again.
