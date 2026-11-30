---
name: creatoros-agent-posts
description: Creator OS Agent Posts. Drop a finished vertical video and Creator OS transcribes it, pulls the "comment X" keyword, writes platform captions and hashtags, paints a branded 9:16 cover from your reference photos, books the next free slot, schedules it to every connected social, and arms the comment-to-DM funnel. Use when the user wants to post a video, schedule agent posts, check the cut sheet, or tune their brand kit (logos, colours, fonts, voice, posting hours).
---

# creatoros-agent-posts

This is a Creator OS skill. Its full playbook loads from your Creator OS account, so it's always the current version:

1. Call the Creator OS MCP tool `skills_get` with `name: "creatoros-agent-posts"`.
2. Follow the playbook it returns, step by step, with the Creator OS tools.

The full skill comes with any Creator OS plan, including the free trial. If `skills_get` answers that it's locked,
tell the user to start a trial at https://www.creatoros.ca/subscribe (or sign in), then try again.
