---
name: approve-posts
description: "Turn on post approvals for a workspace, so posts made by agents (this chat, Posty, Clippy) wait for a person's sign-off before they go out, then review the queue and approve or reject. Off by default: most creators post and learn from the numbers. Use when the user says I want to approve posts first, review before publishing, approval queue, a client or creator must sign off, or show me what's waiting for approval. Also turns approvals off again."
metadata:
  version: "2"
  group: "Posty"
  title: "Approve Posts"
---

# Approve Posts

Approvals are a switch per workspace, **off by default**: agents' posts go out as scheduled and the analytics show
what works. Turn them on only when the user asks, e.g. a brand that signs off on a client's or a creator's posts.

With approvals on, every post an agent makes (an MCP connection like this one, Posty, Clippy) is saved as
`pending_approval` and goes nowhere until it's approved. Approving schedules it for its time (or publishes within a
couple of minutes if that time has passed); rejecting sends it back to drafts. Posts the owner makes in the Creator
OS app are never held.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## 1. Turn it on (or check)

`post_approvals_get`. Off and the user wants approvals: explain the above in one or two lines, then
`post_approvals_set` with `enabled: true`. To stop holding posts later: `enabled: false` (posts already waiting stay
in the queue until reviewed).

## 2. Agents' posts now wait

Nothing changes in how posts are made: `create_post`, Posty and Clippy work as usual and their posts land in the
queue. One post that should skip the queue: `create_post` with `requires_approval: false`. With approvals off,
`requires_approval: true` is refused.

## 3. Review the queue

`list_posts` with `status: "pending_approval"`. For each, show the caption, media, platforms and time (`get_post` for
the full post).

## 4. Approve or reject

Ask the user for each post, or one clear instruction for a batch ("approve all of Tuesday's"). Then `review_post`
with `post_id` and `decision`:

- `approve`: it goes out at its scheduled time (or in a couple of minutes if that time has passed).
- `reject`: back to drafts. To fix it: `update_post` with the new text, then schedule it again.

A `409` means the post was no longer waiting (already decided or deleted): skip it and say so. Never approve without
the user's explicit yes for that post or that batch.
