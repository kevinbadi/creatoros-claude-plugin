---
name: postanalytics
description: Report how a Creator OS workspace's posts are performing and what to post next. Use when the user asks how their posts, socials or content are doing, which posts did best or worst, how many views or followers they gained, or what to post more of. Pulls real numbers per post and per platform, ranks the winners, compares them to the account's usual, and ends with three concrete next moves.
metadata:
  version: "1"
  group: "Statsy"
  title: "Post Analytics"
---

# Post Analytics

This is a Creator OS skill. Its full playbook loads from your Creator OS account, so it's always the current version:

1. Call the Creator OS MCP tool `skills_get` with `name: "postanalytics"`.
2. Follow the playbook it returns, step by step, with the Creator OS tools.

The full skill comes with any Creator OS plan, including the free trial. If `skills_get` answers that it's locked,
tell the user to start a trial at https://www.creatoros.ca/subscribe (or sign in), then try again.
