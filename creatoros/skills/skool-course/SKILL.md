---
name: skool-course
description: "Build a course in the classroom of a Skool community the user owns or admins: outline it with the user (modules and lessons, from their notes, a video transcript or a doc), create it as a private draft, add every module and lesson with its text, video link and resources, show it, then publish or open it up on a yes. Use when the user says make a Skool course, upload my course to Skool, turn this into a Skool classroom, or add lessons to my course."
metadata:
  version: "1"
  group: "Posty"
  title: "Skool Course"
---

# Skool Course

This is a Creator OS skill. Its full playbook loads from your Creator OS account, so it's always the current version:

1. Call the Creator OS MCP tool `skills_get` with `name: "skool-course"`.
2. Follow the playbook it returns, step by step, with the Creator OS tools.

The full skill comes with any Creator OS plan, including the free trial. If `skills_get` answers that it's locked,
tell the user to start a trial at https://www.creatoros.ca/subscribe (or sign in), then try again.
