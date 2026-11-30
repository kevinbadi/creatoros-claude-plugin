---
name: clippy-pages
description: "Explain and tune how Clippy posts to each page: posts per day, posting hours in the brand's timezone, pausing a page, the queue of clips waiting, how a stronger clip swaps out a weaker booked one, and one page per clip. Use when the user says how often does my clip page post, post more on TikTok, stop posting on this account, why did this clip post and not that one, what's queued, or change my posting hours."
metadata:
  version: "1"
  group: "Clippy"
  title: "Clippy Pages"
---

# Clippy Pages

In Clippy, posting belongs to the page (a connected account), not to the autopilot. Every autopilot that posts to a
page feeds one queue, and the page books its open slots with the best clips waiting. This skill explains that and
changes a page's settings.

## What you need

- At least one autopilot posting to the account (`clipper_autopilot_list`, see `clippy-autopilot-setup`).
- If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>`.

## How a page works

- **Budget and hours:** each page has `posts_per_day` (1 to 24, default 6), `start_hour` (default 8) and `end_hour`
  (default 24), in the workspace's timezone. Slots are spread evenly across those hours and never closer than about
  2 hours to any other post on the account.
- **Timezone:** the workspace's posting timezone. `posting_slots_get` shows it; `posting_slots_set { timezone }`
  changes it (ask first: it also moves where Posty books its posts).
- **The queue:** clips over their autopilot's bar, made in the last few days, not thumbed down, not already on that
  page and not the same moment of the same video as something on it. Best score first.
- **Booking:** the page fills every open slot through tomorrow, so the posts show on the content calendar.
- **Swaps:** a new clip that beats the weakest booked one by about 5 points takes its slot, if that slot is 30 or
  more minutes away. The swapped clip goes back in the queue.
- **One page per clip:** an autopilot with `one_page_per_clip: true` gives each clip to only one of its pages.
- **Paused:** a paused page books nothing new. Clips keep waiting in the queue.

## Steps

1. **See the pages.** `clipper_pages` returns each page's budget, hours, paused, the next post, posts booked today,
   the `queue` of clips waiting and its recent posts.
2. **See what is booked.** `clipper_list_clips { posted: true, sort: "recent" }` and `clipper_get_clip` show post
   status and links; `list_posts` shows the calendar.
3. **Change a page** (on the user's go). `clipper_page_update { account_id, posts_per_day, start_hour, end_hour,
   paused }` with the page's acc_ id and only the fields to change. Start and end hour must differ. Booked posts
   follow on the next worker pass.
4. **Change what feeds it.** `clipper_autopilot_update { autopilot_id, ... }`: `virality_threshold` (the bar),
   `account_ids` (which pages), `one_page_per_clip`, `autopost`, or `enabled: false` to stop an autopilot entirely.
   The autopilot's own `posts_per_day` and `max_per_network` don't decide posting any more: the page does.
5. **Remove one booked post** (ask first). Find it with `list_posts` and remove it with `delete_post`; or thumb the
   clip down (`clipper_rate_clip { feedback: "down" }`) so it isn't picked again.

## Tell the user

Per page: posts a day, hours, next post time, how many posted today, how many clips wait and the best score waiting.
If the queue is empty, say why (no new videos, or scores under the bar).

## Common problems

- **Page posts less than its budget:** not enough clips over the bar. Lower the bar a few points or add creators.
- **Posts at odd hours:** the workspace timezone is wrong; check `posting_slots_get`.
- **Same moment on two pages:** turn on `one_page_per_clip` for that autopilot.
- **Want to stop one account only:** pause that page (`clipper_page_update { account_id, paused: true }`); the
  autopilot keeps posting to its other pages.
