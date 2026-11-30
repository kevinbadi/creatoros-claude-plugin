---
name: approve-posts
description: "Let an agent write and schedule posts that wait for the owner's sign-off: each one is saved as pending approval and nothing goes out until the owner approves it (or rejects it back to drafts). Use when the user says let me approve posts first, review before publishing, approval queue, I want to sign off on what the agent posts, or show me what's waiting for approval. Also lists the queue and approves or rejects in bulk."
metadata:
  version: "1"
  group: "Posty"
  title: "Approve Posts"
---

# Approve Posts

An agent drafts the posts; the owner decides. A post made with `requires_approval: true` sits in status
`pending_approval` and never publishes until `review_post` approves it. Approving schedules it for its time, or
publishes it within a couple of minutes when that time has already passed. Rejecting sends it back to drafts.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## 1. Write posts into the queue

For each post the user (or another skill: Posty, a content plan) wants:

1. Pick a time. `posting_slots_get` lists the next open slots on the workspace's posting grid; use one of those as
   `schedule_at` unless the user named a time.
2. `create_post` with the usual fields (`content`, `platforms`, `media`, `schedule_at`, `account_ids` when a network
   has several accounts) plus `requires_approval: true`. Links in the caption or `first_comment`: use the offer's
   tracked link from `smarty_get` (`offers[].trackedUrl`, add `?s=posty`) so clicks are counted.
3. Tell the user what is waiting: platform, time, the first line of the caption.

Never use `requires_approval` with `draft: true` (a draft is already not going out).

## 2. Review the queue

`list_posts` with `status: "pending_approval"`: every post waiting, oldest first is easiest to review. For each,
show the caption, media, platforms and time (`get_post` for the full post).

## 3. Approve or reject

Ask the user for each post, or one clear instruction for a batch ("approve all of Tuesday's"). Then `review_post`
with `post_id` and `decision`:

- `approve`: it goes out at its scheduled time (or in a couple of minutes if that time has passed).
- `reject`: it goes back to drafts. To fix and resubmit: `update_post` with the new text, then approve it, or
  create it again with `requires_approval: true`.

A `409` means the post was no longer waiting (already approved, rejected or deleted): skip it and say so.

Never approve without the user's explicit yes for that post or that batch.
