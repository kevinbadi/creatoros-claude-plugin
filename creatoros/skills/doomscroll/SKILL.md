---
name: doomscroll
description: "Run a Scrolly search right now and show the outliers it found, ranked: small accounts whose videos beat their follower count, with views, how far each beat the creator's usual, the hook and why it travelled. Use when the user says doomscroll for me, find viral videos about X, what's blowing up in my niche, or search TikTok for outliers. Ends with a ranked list of videos to study, like or remake."
metadata:
  version: "1"
  group: "Scrolly"
  title: "Doomscroll"
  beta: "true"
---

# Doomscroll

Scroll TikTok so the user doesn't have to: one search now, then the outliers it kept, best first.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## 1. Pick the search

1. `scrolly_get`: current topics, the follower ceiling and today's usage. If today's search cap is used up, say so
   and show the existing feed instead (step 4).
2. Use the user's phrase if they gave one. Otherwise suggest one from their topics. Write it the way viewers type
   it ("gta 6 leak reaction", not "GTA 6 content").

## 2. Run it

`scrolly_search_now` with `query`. It counts against the daily cap. New videos appear as each one is analysed,
usually within a few minutes.

## 3. Read what the scout noted

1. `scrolly_searches` with `limit: 5`: find this search (newest first) and its counts: seen, kept (small account,
   huge views), scouted and standouts.
2. `scrolly_get_search` with its `search_id`: every video the scout noted, standouts first, with the scout's
   score (0 to 100), note and numbers (views per follower, share, save and comment rates, views per hour).

If the search kept nothing, say so plainly and suggest a broader phrase or a higher `max_followers`
(`/scrolly-setup`).

## 4. Show the ranked outliers

`scrolly_feed` (default filter, `limit: 20`) for the close-watched standouts. Those still being analysed show under
`watching`: say how many and that they land in a few minutes.

For the top 5 to 10, show:

- The creator (@handle, followers) and the original link. Always credit and link the original.
- Views, and `outlier_x` (views against the creator's usual) or views per follower.
- The hook: the second it lands and what we see, hear and read.
- `why` (one line) and `style_tag`.

Rank by `outlier_x`, then views per follower. Never fill in a number the tools didn't return.

## 5. Next

Ask which ones to like or skip, and call `scrolly_react` with `video_id` and `reaction` (`like`, `skip`) for each:
likes steer the next searches and rank that style higher.

Offer `/reverse-engineer-video` for a full breakdown, `/make-one-like-this` to script their version, or
`/steal-this-edit` to give the edit to Clippy.
