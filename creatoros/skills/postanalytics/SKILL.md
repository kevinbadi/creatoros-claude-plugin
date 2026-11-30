---
name: postanalytics
description: Report how a Creator OS workspace's posts are performing and what to post next. Use when the user asks how their posts, socials or content are doing, which posts did best or worst, how many views or followers they gained, or what to post more of. Pulls real numbers per post and per platform, ranks the winners, compares them to the account's usual, and ends with three concrete next moves.
metadata:
  version: "1"
  group: "Statsy"
  title: "Post Analytics"
---

# Post analytics

Give the owner a clear read on what's working, from their real numbers, in one short report. Every number comes
from a tool call; never estimate or invent one.

If the plan has several workspaces, call `workspaces_list` first and ask which one (or report each), then pass
`workspace=<id>` to every tool below.

## 1. Pick the window

Default to the last 30 days. Use the user's window if they named one ("this week", "since I started posting
daily"). Note today's date and the exact range you report on.

## 2. Pull the numbers

1. `list_accounts`: the connected accounts and their platforms.
2. `get_post_analytics` for the window, sorted by views: every published post with views, likes, comments,
   shares and engagement.
3. `get_daily_metrics` for the same window: posts and views per day (for the trend and posting consistency).
4. `get_follower_stats` for the window: followers gained per account.
5. `get_best_time_to_post`: when this audience engages most.

If a platform returns no data (a new account, analytics still syncing), say so instead of showing zeros.

## 3. Work it out

- **Totals:** posts published, views, engagement, followers gained, per platform and overall.
- **The usual:** the median views per post for each account. A post's multiple of that median is how much it
  beat or missed the account's usual (a 5x post on a small account matters more than a big number on a big one).
- **Top 3 and bottom 3** by that multiple, each with its first line or title, platform, date, views, and the
  multiple.
- **Patterns:** what the top posts share that the bottom ones don't: the hook, the topic, the format (talking
  head, clip, carousel, text), the length, the posting time. Only claim a pattern at least two winners show.
- **Consistency:** posts per week, and whether views rose or fell with it.

## 4. Report

Keep it scannable:

1. One line: the headline (e.g. "Views up 42% on 18 posts; TikTok carried it").
2. A small table per platform: posts, views, engagement rate, followers gained.
3. Top 3 posts with why each worked. Bottom 3 with what to change.
4. Three next moves, each specific enough to act on today (a hook to reuse, a format to double, a time slot from
   `get_best_time_to_post`, a platform to drop or push).

Offer to schedule the next posts (Posty), clip more of what's working (Clippy), or study competitors' winners
(Scrolly) when one of the next moves calls for it.
