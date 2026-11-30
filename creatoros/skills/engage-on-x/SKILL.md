---
name: engage-on-x
description: "Grow on X by engaging like a person: find the right accounts and conversations in the niche, then follow, repost and bookmark a few deliberately, with reply ideas, from the user's connected X account. Use when the user says grow my X, engage on Twitter, find people to follow, or join conversations in my niche."
metadata:
  version: "1"
  group: "Posty"
  title: "Engage on X"
  beta: "true"
---

# Engage on X

A short daily engagement session, never bulk actions.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## 1. Find the conversations

`smarty_get` for the niche, audiences and competitors. `x_engage` with `action: "search"` and a query per topic
(keywords, a competitor's handle, a question the audience asks), `limit` 20.

## 2. Pick

From the results: up to 10 accounts worth following (active, on topic, similar size or a bit bigger), 3 to 5 posts
worth reposting (useful to the user's audience) and 3 to 5 worth replying to. Show them with why.

## 3. Act after approval

`x_engage` `follow` (`target_user_id`), `repost` or `bookmark` (`tweet_id`). Replies: draft each in the brand voice
and post them from the X app (reply posting isn't automated here). Keep it under about 20 actions a day: X limits and
flags bulk activity.

## 4. Keep it going

Suggest doing this daily, and turning the best replies into posts (`schedule-post`).
