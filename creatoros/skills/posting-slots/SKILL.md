---
name: posting-slots
description: "Set the time slots a workspace posts in (e.g. 9am, 1pm and 7pm every day) and keep every post inside them: Posty books into the slots on its own, and anything scheduled here goes into the next free slot through the schedule post endpoint. Takes a finished video, rebuilds it for every network (size, shape, length, caption) with Format and books each version into a slot. Use when the user says only post at these times, set my posting slots, post in my slots, fill my slots, queue this in the next slot, or reformat this and schedule it."
metadata:
  version: "1"
  group: "Posty"
  title: "Posting Slots"
---

# Posting Slots

The workspace has one set of posting slots: whole hours each day in its timezone. Posty (`agent_posts_create`)
only books into them, and this skill schedules everything else into them too, so the calendar stays on the grid.
A slot is taken once anything is scheduled in it (Posty, `create_post`, the web or the app).

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to
every tool below. Each workspace has its own slots.

## 1. Set the slots

`posting_slots_get`: the current `hours`, `timezone` and `open` (the next 14 free slots as ISO times). The default
is 3pm, 6pm, 9pm and 12am New York time.

If the user wants other times:
- Turn them into whole hours, 0 to 23, at most 8 a day ("9am, lunch and 7pm" = [9, 12, 19]). A time on the half
  hour can't be a slot: say so and offer the hour before or after.
- Ask the timezone if it isn't clear (an IANA name, e.g. America/Los_Angeles).
- If they ask for times by network ("TikTok at 7pm only"), say the slots are per workspace, every network shares
  them. Offer to schedule that network's posts only at that hour inside the grid instead.
- Show the new times and ask for a yes, then `posting_slots_set` with `hours` and / or `timezone`.

Slots are the same every day. Posts already scheduled don't move. A post booked before the change that is off the
new grid stays where it is; offer to move it (step 5).

## 2. Get the video in

- A file the user has: `create_upload_link`, give them `upload_page`, wait until they say it's done, then
  `get_upload` (`upload_id`) for the `med_` id.
- A public file URL, or a TikTok / Reels / YouTube / X link: pass it to `format_create` as it is.
- Text or images only: skip to step 4, there is nothing to reformat.

## 3. Rebuild it for every network

1. `list_accounts`: the connected networks. Format only for those (and any the user names). A network with
   several accounts needs `account_ids` later, so ask which ones. `get_account_health` catches accounts that need
   reconnecting before the slot.
2. Caption: the user's own, or written in the brand's voice from `smarty_get`.
3. `format_create` with `video_url`, `platforms` (the connected ones), `caption`, `title` (YouTube), `notes`
   (what it's about, the offer, the link, words to avoid) and `fit` (`auto` by default: crops when the shape is
   close, otherwise lays the whole frame over a blurred copy; `crop`, `blur` or `pad` if they prefer).
4. Poll `format_get` (`job_id`) every 30 to 60 seconds until the status is `done` or `failed`.
5. Per network, show: status (done, failed, skipped), shape and size, whether it was trimmed to the network's
   limit, the caption, the title, any warnings and the `video_url` to watch. Point out `skipped` outputs (too
   short for that network) and trimmed ones. Ask if a caption should change.

`format_specs` explains any limit (lengths, sizes, caption limits, hashtag caps, clickable links).

## 4. Pick the slots

`posting_slots_get` again for fresh `open` times. Then plan with the user:
- One video to every network: all in the same slot (the next open one), or one network per slot if they want
  them spread.
- Several videos: one per slot, in order, unless they say otherwise.
- "Tomorrow evening" and the like: the first open slot that matches.

Never pick a time that isn't in `open`. If the user insists on another time, it's their call, but say it's off
their slots and that Posty will treat that hour as taken.

## 5. Confirm, then book

Show the full list: network, account, caption first line and the slot in the user's timezone. Get an explicit
yes, then one `create_post` per network (each has its own video). From a Format output, its `post` body gives
`platforms`, `post_type`, `content`, `title`, `media` and `cover`; add:
- `schedule_at`: the slot (ISO), and `timezone`: the slots' timezone,
- `account_ids` where the network has several accounts,
- `content` replaced if the user changed a caption,
- optional `first_comment` for a link (see `/first-comment`).

Without Format (text, images, or the user wants the original file everywhere), it's one `create_post` with
`platforms`, `content`, `media`, `schedule_at` and `timezone`.

To move a post that's off the grid: `list_posts` with `status: "scheduled"`, then `update_post` with `post_id` and
an `open` slot as `schedule_at`, after a yes.

## 6. Report

`get_post` for each `post_id`: one line per network with the slot and status. Say which networks were skipped and
why, and how many open slots are left this week. Offer Posty (`agent_posts_create`) for the next finished video:
it picks the next free slot, writes the captions and makes the cover on its own.
