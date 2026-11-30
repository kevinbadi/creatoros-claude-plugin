---
name: skool-post
description: "Post to one or several Skool communities the user owns or admins: title, body, category, images, files, video embeds and polls, with an optional email to every member. Use when the user says post in my Skool, announce this to my community, cross-post to my Skool groups, or add a poll in Skool. Skool has no scheduling, so posts go out now, after the user says yes."
metadata:
  version: "1"
  group: "Posty"
  title: "Post to Skool"
---

# Post to Skool

This is a Creator OS skill. Its full playbook loads from your Creator OS account, so it's always the current version:

1. Call the Creator OS MCP tool `skills_get` with `name: "skool-post"`.
2. Follow the playbook it returns, step by step, with the Creator OS tools.

The full skill comes with any Creator OS plan, including the free trial. If `skills_get` answers that it's locked,
tell the user to start a trial at https://www.creatoros.ca/subscribe (or sign in), then try again.
