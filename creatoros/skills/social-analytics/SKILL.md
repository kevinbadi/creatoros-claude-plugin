---
name: social-analytics
description: "Report how a Creator OS workspace's accounts are growing: followers gained per account, views, reach and engagement over time, the best days and times to post, all compared with the previous period. Use when the user asks how their accounts or socials are growing, how many followers they gained, whether reach is up or down, how this month compares to last, or when to post. Account level, not single posts (that is postanalytics). Ends with a growth table per account and three next moves."
metadata:
  version: "1"
  group: "Statsy"
  title: "Social Analytics"
---

# Social Analytics

Show the owner how each account is growing, from their real numbers, against the period before. Every number
comes from a tool call; never estimate or invent one. For single posts, use the `postanalytics` skill instead.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## 1. Pick the window

Default to the last 30 days, compared with the 30 days before. Use the user's window if they named one ("this
week", "since January"). Write down today's date and the exact from / to dates (YYYY-MM-DD, UTC days).

## 2. Pull the numbers

1. `list_accounts`: the connected accounts, their platforms and acc_ ids.
2. `analytics_dashboard` with `from_date`, `to_date` and `compare: "previous_period"`: totals (impressions,
   reach, views, likes, comments, shares, saves, clicks), follower growth and a per-day series, for this period
   and the one before. Call it again with `platform` for each network the user cares about to split it.
3. `get_follower_stats` with `from_date`, `to_date` and `granularity: "weekly"` (or `daily` for windows under
   a month): followers and growth per account.
4. `get_daily_metrics` with `from_date` / `to_date`: posts and views per day, to tie growth to posting.
5. `get_best_time_to_post` (once overall, then per `account_id` for the main accounts): the days and hours this
   audience engages most.
6. Instagram accounts: `instagram_online_followers` with the `account_id`: followers online by hour over the last
   30 days. Use it to confirm or correct the best-time answer. It needs 100+ followers and runs up to 48 hours behind.
7. Optional, when one account jumped or dropped: `post_metrics` with that `account_id` and the window to see
   which posts drove it.

A network that returns nothing (new account, analytics still syncing, the add-on missing) gets a line saying so,
not zeros. Follower counts from a network that skipped a day can jump: call out a change that looks impossible
instead of reporting it as growth.

## 3. Work it out

- **Growth per account:** followers at the start and end, followers gained, and % growth. Compare with the
  previous period's gain.
- **Reach and views:** this period vs the previous one, per network, as numbers and % change.
- **Engagement rate:** (likes + comments + shares + saves) / views (or reach where views are missing). Say which
  base you used.
- **Consistency:** posts per week from `get_daily_metrics`, and whether views moved with it.
- **Timing:** the top 3 day + hour slots, in the owner's timezone (ask if unknown; the tools use UTC).

## 4. Report

1. One headline line (e.g. "Up 1,240 followers, 38% more than last month; Instagram led").
2. A table per account: followers gained (this vs last period), views, reach, engagement rate, posts.
3. What changed: the one or two biggest moves and the likely cause, only when the data shows it.
4. Best times to post, per main account.
5. Three next moves, each specific: a slot to post in, an account to push or pause, a cadence to keep.

Offer `postanalytics` for which posts did it, `audience-demographics` for who the followers are, and Posty
(`auto-post`) to book posts into the best slots.
