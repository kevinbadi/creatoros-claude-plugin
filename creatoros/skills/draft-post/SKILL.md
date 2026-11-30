---
name: draft-post
description: "Save posts as drafts in Creator OS and finish them later: list drafts, edit the caption or media, then schedule or publish them. Use when the user says save this as a draft, don't post it yet, park this idea, show my drafts, or finish my draft. Nothing goes out until the user says yes to a time or to publishing now."
metadata:
  version: "1"
  group: "Posty"
  title: "Draft Posts"
---

# Draft Posts

A draft holds a post (caption, media, networks) without publishing it, so the user can come back and finish it.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## 1. Save a draft

1. `list_accounts` for the networks the draft will go to. A network with several connected accounts needs
   `account_ids`.
2. Media, if any: `upload_media_from_url` (`url`) for a public file, or `create_upload_link` then `get_upload`
   (`upload_id`) for a file the user has. Keep the `med_` ids.
3. Writing the caption for them? Read `smarty_get` first and write in the brand's voice (tone, words to use and
   avoid, offers and links).
4. `create_post` with `platforms`, `content`, `media`, `draft: true` (plus `title`, `cover`, `hashtags`,
   `account_ids` as needed). Nothing is published.
5. Show the `post_id` and what was saved.

## 2. Find drafts

`list_posts` with `status: "draft"` (add `search` to match caption text, `platform`, `limit`). Show each with its
networks, first line, media count and when it was created. `get_post` (`post_id`) for one in full.

## 3. Finish a draft

Edit with `update_post` (`post_id` plus any of `content`, `media`, `cover`). `draft: true` keeps it a draft.

Check the caption for X or Threads with `check_caption_length` (`text`) before it goes out.

## 4. Send it (confirm first)

Show the final caption, media, networks and when. Then, on a yes:

- Schedule: `update_post` with `post_id`, `schedule_at` (ISO 8601) and `timezone`. Suggest a time from
  `get_best_time_to_post` if they have none.
- Publish now: `update_post` with `post_id` and `publish_now: true`.

Then `get_post` to show each platform's status.

## 5. Clean up

Delete a draft only when the user asks: `delete_post` with `post_id`, after confirming which one.

## 6. Report

List the drafts touched and their new status. Offer `/schedule-post` for more scheduling or `/first-comment` when a
draft has a link that belongs in the comments.
