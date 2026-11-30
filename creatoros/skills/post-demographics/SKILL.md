---
name: post-demographics
description: "Find out who watched or engaged with specific posts: age, gender, country and city, per post, where the network gives it. Use when the user asks who saw a video, where a post's viewers are from, which ages or genders watched it, or whether a post reached a new audience. Tells the truth about each network: YouTube gives per-video viewer demographics, others only give live per-post insights where the platform supports it, and many give audience data for the account only. Ends with a per-post audience summary."
metadata:
  version: "1"
  group: "Statsy"
  title: "Post Demographics"
---

# Post Demographics

This is a Creator OS skill. Its full playbook loads from your Creator OS account, so it's always the current version:

1. Call the Creator OS MCP tool `skills_get` with `name: "post-demographics"`.
2. Follow the playbook it returns, step by step, with the Creator OS tools.

The full skill comes with any Creator OS plan, including the free trial. If `skills_get` answers that it's locked,
tell the user to start a trial at https://www.creatoros.ca/subscribe (or sign in), then try again.
