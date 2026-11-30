---
name: fake-engagement-check
description: "Check whether a post's or an account's numbers look real: authenticity scores that flag bought views, likes, comments and followers, with what looks off. Use before paying an influencer or creator, when a post spikes strangely, or when the user asks are these followers real, is this creator legit, or check for fake engagement."
metadata:
  version: "1"
  group: "Statsy"
  title: "Fake Engagement Check"
  beta: "true"
---

# Fake Engagement Check

Vet before you pay, and explain the verdict in plain words.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## 1. What to check

- A post: `authenticity_check` with its `post_id` (one of the workspace's), or open a tracking window on any public
  post first (`track_post`) and check it once readings exist.
- An account: `authenticity_check` with `account_id` lists its posts' scores; `max_score` finds the worst.

## 2. Read the scores

Report the score, what drove it (engagement out of line with reach, comment patterns, sudden jumps) and the trend
across posts. One low post is noise; a pattern is the signal.

## 3. Verdict

One of: looks real, a few red flags, or likely inflated. With the evidence in two or three lines and what to ask the
creator for (their own insights screenshot, audience country split).

## 4. For a deal

When paying a creator: suggest paying on tracked results (a tracked link per creator from `tracked-links`, and
`track_post` on their post) rather than follower count.
