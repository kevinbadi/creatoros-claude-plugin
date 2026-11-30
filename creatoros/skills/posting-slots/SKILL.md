---
name: posting-slots
description: "Set the time slots a workspace posts in (e.g. 9am, 1pm and 7pm every day) and keep every post inside them: Posty books into the slots on its own, and anything scheduled here goes into the next free slot through the schedule post endpoint. Takes a finished video, rebuilds it for every network (size, shape, length, caption) with Format and books each version into a slot. Use when the user says only post at these times, set my posting slots, post in my slots, fill my slots, queue this in the next slot, or reformat this and schedule it."
metadata:
  version: "1"
  group: "Posty"
  title: "Posting Slots"
---

# Posting Slots

This is a Creator OS skill. Its full playbook loads from your Creator OS account, so it's always the current version:

1. Call the Creator OS MCP tool `skills_get` with `name: "posting-slots"`.
2. Follow the playbook it returns, step by step, with the Creator OS tools.

The full skill comes with any Creator OS plan, including the free trial. If `skills_get` answers that it's locked,
tell the user to start a trial at https://www.creatoros.ca/subscribe (or sign in), then try again.
