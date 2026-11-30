---
name: auto-post
description: "Posty end to end: hand over a finished video and Creator OS transcribes it, writes each network's caption in the brand voice, paints a cover, renders a version per network, books the next free posting slot and schedules it to every connected video account, with an optional comment-to-DM link, Trial Reel and virality gate. Use when the user says post this video, auto post, schedule my video, upload and post everywhere, or find me a slot. Also checks progress and retries, releases or deletes. Ends with the post booked and its slot confirmed."
metadata:
  version: "1"
  group: "Posty"
  title: "Auto Upload + Slots"
---

# Auto Upload + Slots

Posty takes a finished vertical video and does the rest. The owner only decides what to override.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## 1. Look at the desk

`agent_posts_list`: the workspace's Posty posts, the accounts it posts to (targets), the next free slot and the
saved defaults. Slots default to 3pm, 6pm, 9pm and 12am ET (from the workspace's posting hours). If no video
accounts are connected, stop and offer `get_connect_link`.

## 2. Get the video in

A public link: `upload_media_from_url` with `url`. A file the user has: `create_upload_link`, give them
`upload_page`, then `get_upload` with the id once they say it's done. Keep the med_ id.

## 3. Choose what Posty decides

Everything is optional; left out, Posty does it:
- `platforms` or `account_ids` (default: every connected video account).
- `scheduled_for` (ISO 8601, 5 minutes to 90 days ahead; default: the next free slot).
- `caption` and `title` (default: written per network from the transcript and Smarty's voice; `auto-captions`
  writes them for review first if the owner wants to see them).
- `cover_url` (default: painted from the brand photos).
- Comment-to-DM on Instagram and Facebook: `resource_url` (the link), `keyword` (default: picked from the video,
  e.g. a spoken "comment the word X"), `dm_note`. Offers and links live in `smarty_get`.
- `trial_reel`: "manual" or "auto" for the Instagram Reel (200+ followers; see `trial-reel`).
- `virality_mode`: "score" (score it first) or "gate" (hold it if under `virality_threshold`, default 70).

## 4. Confirm, then hand it over

Show: the video, accounts, the slot (the next free one from step 1, or theirs), overrides, the DM link and
keyword, trial reel, virality. On an explicit yes, call `agent_posts_create` with `video_url` and the chosen
fields. It takes a few minutes.

## 5. Follow it

Poll `agent_posts_get` with `job_id`: status (queued, working, scheduled, published, held, failed, draft), the
step, the copy per network, `scheduled_for`, the cover, renders per network and the Virality score. Show the
final copy and slot once it is `scheduled`.

- **failed:** read `error`; fix the cause (reconnect an account, a bad file), then on a yes `agent_posts_retry`.
- **held** (under the virality bar): show the score and its notes; post anyway only on a yes with
  `agent_posts_release`.
- **Take it off the schedule:** confirm, then `agent_posts_delete` (a published post stays on the networks).

Offer `postanalytics` in a few days to see how it did.
