---
name: track-any-post
description: "Follow the real numbers of any public post, even one the user didn't publish: a collab, a creator they paid, a competitor's viral post. Opens a tracking window that reads views, likes, comments and shares straight from the network over days, then reports the curve. Use when the user says track this post, how is this creator's post doing, did the collab deliver, or watch a competitor's post."
metadata:
  version: "1"
  group: "Statsy"
  title: "Track Any Post"
  beta: "true"
---

# Track Any Post

Numbers from the network itself, not screenshots.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## 1. Open a window

The user gives the post's public link. `list_accounts` for a connected account on the same network. Then
`track_post` with `action: "open"`, that `account_id`, the `url` and `tracking_days` (7 for a quick read, 30 for a
paid collab). A post published through Creator OS: `post_id` instead.

## 2. Check in

`track_post` with `action: "get"` and the `window_id`: every reading so far. `action: "list"` shows every window.

## 3. Report

The curve: views at 1 hour, 1 day, 3 days, 7 days; engagement rate; when it flattened. For a paid collab, compare to
what was promised and to the creator's usual (their other posts), and price per 1,000 views. For a competitor, what it
did differently. Run `authenticity_check` on the post when numbers jump in a way that looks bought.

## 4. Close it

`track_post` `cancel` when done, or let it run out.
