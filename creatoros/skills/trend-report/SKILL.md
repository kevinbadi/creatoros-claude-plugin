---
name: trend-report
description: "A weekly summary of what's rising in the user's Scrolly topics: what it searched, the new outliers this week, the styles and hooks showing up again and again, the sounds spreading, and which styles the user liked, made or skipped. Use when the user says trend report, what's trending in my niche, what did Scrolly find this week, or weekly recap. Ends with the week's top videos, the rising patterns and three moves for next week."
metadata:
  version: "1"
  group: "Scrolly"
  title: "Trend Report"
  beta: "true"
---

# Trend Report

What moved in the user's niche over the last 7 days, from Scrolly's own searches. Every number comes from a tool.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## 1. Set the window

Default: the last 7 days, ending today. Use the user's window if they named one. State the exact dates.

## 2. Pull the data

1. `scrolly_get`: topics, learned searches, feed counts (unseen, liked, made, skipped), today's usage.
2. `scrolly_searches` with `limit: 200`: keep the searches in the window. Per search: the phrase, where it came
   from (topic, learned from likes, manual), seen, kept, scouted and standouts.
3. `scrolly_feed` with `filter: "all"`, `limit: 50`, paging with `offset` until the cards are older than the
   window. Each card has its numbers, `style_tag`, hook, sound (and how many videos use it) and the user's
   reaction.

If Scrolly is paused or ran no searches in the window, say so and offer `/scrolly-setup`.

## 3. Work it out

- **Searches:** which topics produced the most standouts, and which found nothing (candidates to drop).
- **New outliers:** this week's top 5 by `outlier_x`, then views per follower: @creator, views, the hook, `why`,
  link. Credit every creator.
- **Rising styles:** `style_tag` counts this week, and the hook types that repeat. Only call something a trend if
  three or more videos show it.
- **Sounds:** sounds used by two or more of this week's videos, with their reach.
- **Your taste:** which styles the user liked, marked "make" or skipped (the reaction on each card), and how that
  steers Scrolly (likes and makes rank a style higher and feed the learned searches; skips push it down).

## 4. Report

1. A one-line headline (e.g. "12 new outliers; talking-head skits ran 3 of the top 5").
2. Top 5 outliers.
3. Rising styles, hooks and sounds.
4. Your taste this week.
5. Three moves for next week: a topic to add or drop (`/scrolly-setup`), a video to remake
   (`/make-one-like-this`), an edit to hand to Clippy (`/steal-this-edit`).

Ask which unreacted outliers to like or skip, and call `scrolly_react` with `video_id` and `reaction` for each.
