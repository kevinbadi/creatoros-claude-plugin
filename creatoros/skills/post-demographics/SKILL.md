---
name: post-demographics
description: "Find out who watched or engaged with specific posts: age, gender, country and city, per post, where the network gives it. Use when the user asks who saw a video, where a post's viewers are from, which ages or genders watched it, or whether a post reached a new audience. Tells the truth about each network: YouTube gives per-video viewer demographics, others only give live per-post insights where the platform supports it, and many give audience data for the account only. Ends with a per-post audience summary."
metadata:
  version: "1"
  group: "Statsy"
  title: "Post Demographics"
---

# Post Demographics

Show who a specific post reached. Per-post audience data is patchy across networks, so check what each one
actually returns and say plainly when only account-level data exists. Never fill a gap with a guess.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## What each network gives per post

- **YouTube:** yes. `youtube_demographics` with `account_id` and `video_id` returns age and gender as viewer
  percentages and country as view counts for that one video. Signed-in viewers only, 2 to 3 days behind, and a
  low-traffic video can come back empty.
- **Instagram, Facebook, TikTok, LinkedIn:** maybe, through live insights. `api_read` with path
  `/v1/metrics/insights` and query `{ accountId, platformPostId, groupBy: "demographic" }` asks the network for
  that post's audience. Check first with `api_read` path `/v1/metrics/catalog` and query
  `{ entity: "insights", platform: "<network>" }` which segments exist. If the answer lists the metric under
  `meta.unavailableMetrics` or returns a 400, the network has no per-post audience: say so.
- **X, Threads:** no audience data per post or per account.

## 1. Pick the posts

Ask which posts, or offer the top ones. `get_post_analytics` (with `from_date`, `to_date`, `sort_by: "views"`,
`order: "desc"`) or `post_metrics` with an `account_id` list the published posts with their numbers. Keep each
post's platform, account and the network's own post id (the YouTube video id, the platform post id), which the
calls below need.

## 2. Pull the audience per post

For each post:
1. YouTube: `youtube_demographics` with `account_id`, `video_id` and optionally `breakdown: "age,gender,country"`.
2. Other networks: the catalog check above, then `api_read` `/v1/metrics/insights` with
   `{ accountId, platformPostId, groupBy: "demographic", breakdown: "<segments from the catalog>" }`.
3. Also pull its reach numbers with `post_metrics` (`post_id`) so you can say how many people the shares apply to.

## 3. Fall back to the account, labelled as such

When a post has no audience data, offer the account's audience instead, clearly marked "account, not this post":
`instagram_demographics` with `metric: "engaged_audience_demographics"` (people who engaged recently, the closest
thing Instagram offers), `tiktok_demographics` (followers, not viewers), `facebook_demographics` (country and city
only), `linkedin_demographics` (company pages only). Or run the `audience-demographics` skill.

## 4. Report

Per post: the first line or title, platform, date, views, then the top age band, gender split, top 3 countries
and cities, each with its share. Mark the data source (per post or account fallback) and how far behind it is.
If several posts have data, compare them: which one reached an audience the account usually doesn't, and what
that post did differently. End with one or two content ideas aimed at the audience that showed up.
