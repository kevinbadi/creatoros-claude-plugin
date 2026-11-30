---
name: add-cover-photo
description: "Add a Cover Photo: make a video's cover from what the video says and the creator's own Smarty assets. Reads the transcript, writes a hook in the brand voice, picks the Smarty brand photo whose expression fits, lays it out in the brand kit (colours, fonts, logo) and sets it as the cover on a new post, a scheduled post or an Agent Post. Use when the user says make a cover, add a cover, set the thumbnail, make a Reel cover for this video, or change the cover of my scheduled reel."
metadata:
  version: "2"
  group: "Posty"
  title: "Add a Cover Photo"
---

# Add a Cover Photo

This is a Creator OS skill. Its full playbook loads from your Creator OS account, so it's always the current version:

1. Call the Creator OS MCP tool `skills_get` with `name: "add-cover-photo"`.
2. Follow the playbook it returns, step by step, with the Creator OS tools.

The full skill comes with any Creator OS plan, including the free trial. If `skills_get` answers that it's locked,
tell the user to start a trial at https://www.creatoros.ca/subscribe (or sign in), then try again.
