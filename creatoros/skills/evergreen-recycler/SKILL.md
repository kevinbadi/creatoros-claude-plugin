---
name: evergreen-recycler
description: "Turn the best older posts into evergreen ones that repost themselves every few weeks or months, with fresh caption variations so they don't look like duplicates. Use when the user says repost my best content, recycle old posts, evergreen posts, or keep my top posts working."
metadata:
  version: "1"
  group: "Posty"
  title: "Evergreen Recycler"
  beta: "true"
---

# Evergreen Recycler

Good posts keep working without new effort.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## 1. Find the evergreen ones

`get_post_analytics` (last 90 to 180 days): the top posts by engagement and saves that aren't tied to a date (no
"this weekend", no news). `posting_patterns` `content_decay` shows how long posts keep working on each network.

## 2. Pick and plan

Show the top 5 to 10 with why each is evergreen. Per post: how often (every 4 to 8 weeks usually, `gap` +
`gap_freq`), how many times (`expire_count`), and 2 or 3 caption variations in the brand voice (`smarty_get`).

## 3. Turn it on

On a yes, `post_recycle` per post with `gap`, `gap_freq`, `expire_count` and `content_variations`. Limits: 10 recycling
posts per account; YouTube and TikTok are left out; on X always give variations.

## 4. Watch

Check the copies' numbers after a cycle (`get_post_analytics`). A copy doing much worse: stop that post with
`post_recycle` `enabled: false`.
