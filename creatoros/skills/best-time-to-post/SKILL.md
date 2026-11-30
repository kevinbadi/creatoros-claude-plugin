---
name: best-time-to-post
description: "Find when the user's audience is actually online and engaging, per network, from their own past posts and Instagram's online followers data, then set the posting schedule to match. Use when the user asks when should I post, best time to post, what time are my followers online, or fix my posting schedule."
metadata:
  version: "1"
  group: "Posty"
  title: "Best Time to Post"
  beta: "true"
---

# Best Time to Post

Times from the account's own data, then the schedule changed to fit.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## 1. The data

- `get_best_time_to_post` per network (or `account_id`): the days and hours that engaged most.
- Instagram: `instagram_online_followers` (when followers are online, by hour).
- `posting_patterns` `posting_frequency`: whether posting more paid off; `content_decay`: how long a post keeps working.

## 2. The answer

Per network: the best 3 slots as plain times in the user's timezone, and how many posts a week the data supports.
Say how much history it rests on; a new account's answer is weak.

## 3. Set the schedule

`posting_slots_get` shows the current grid. Offer the new one and, on a yes, `posting_slots_set` with the hours and
timezone, so Posty and `schedule-post` book into them. Re-check in a month.
