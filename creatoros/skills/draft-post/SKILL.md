---
name: draft-post
description: "Save posts as drafts in Creator OS and finish them later: list drafts, edit the caption or media, then schedule or publish them. Use when the user says save this as a draft, don't post it yet, park this idea, show my drafts, or finish my draft. Nothing goes out until the user says yes to a time or to publishing now."
metadata:
  version: "1"
  group: "Posty"
  title: "Draft Posts"
---

# Draft Posts

This is a Creator OS skill. Its full playbook loads from your Creator OS account, so it's always the current version:

1. Call the Creator OS MCP tool `skills_get` with `name: "draft-post"`.
2. Follow the playbook it returns, step by step, with the Creator OS tools.

The full skill comes with any Creator OS plan, including the free trial. If `skills_get` answers that it's locked,
tell the user to start a trial at https://www.creatoros.ca/subscribe (or sign in), then try again.
