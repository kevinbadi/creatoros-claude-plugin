---
name: scrolly-agent
description: Be Scrolly's brain on your own Claude. Use when scrolly_pending has work (the owner has no AI key in Smarty Keys, or brain "agent"), or to research a Content Rewards campaign, creator, brand or niche before clipping it. Watch each found video through its frame sheets and send scrolly_submit_analysis, then write a study's playbook (moments to clip, footage to download, formats, edits, hooks, on-screen text, captions) with scrolly_submit_playbook so Clippy's first clips already follow what wins.
metadata:
  version: "1"
  group: "Scrolly"
  title: "Scrolly Agent Mode"
  beta: "true"
---

# Scrolly Agent Mode

This is a Creator OS skill. Its full playbook loads from your Creator OS account, so it's always the current version:

1. Call the Creator OS MCP tool `skills_get` with `name: "scrolly-agent"`.
2. Follow the playbook it returns, step by step, with the Creator OS tools.

The full skill comes with any Creator OS plan, including the free trial. If `skills_get` answers that it's locked,
tell the user to start a trial at https://www.creatoros.ca/subscribe (or sign in), then try again.
