---
name: skool-post
description: "Post to one or several Skool communities the user owns or admins: title, body, category, images, files, video embeds and polls, with an optional email to every member. Use when the user says post in my Skool, announce this to my community, cross-post to my Skool groups, or add a poll in Skool. Skool has no scheduling, so posts go out now, after the user says yes."
metadata:
  version: "1"
  group: "Posty"
  title: "Post to Skool"
---

# Post to Skool

Publish a post to a Skool community feed, or the same post to several communities at once.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## Rules

- Skool has no scheduling: posts publish right away. If the user wants it later, tell them to come back then.
- `notify_all` emails every member and cannot be undone. Never turn it on without a separate explicit yes.
- Skool rate-limits writes (about 30 a minute). Don't loop many posts quickly.

## 1. The communities

`skool_list_communities`: the connected Skool account and each shared community with its access. Only
`read_write` communities can be posted to. No Skool connected, or the community isn't shared as read & write:
tell the user to connect or share it from the Connect page in Creator OS, and stop.

## 2. The category

`skool_list_categories` with `community` (the slug) for each target. One category is used automatically. With
several, ask which one and keep its label id.

## 3. Write it

- `title` and `content` (plain text). If you write it, read `smarty_get` for the voice, offers and links.
- `media`: public URLs or `med_` ids of images, videos or any file (PDF, etc.). For a file the user has, use
  `create_upload_link` then `get_upload` (`upload_id`) for the `med_` id.
- `video_links`: YouTube, Vimeo, Loom or Wistia links, embedded as players.
- `poll_options`: the poll choices, to attach a poll.

## 4. Confirm, then post

Show: communities, category per community, title, body, attachments, poll choices, and whether every member gets
an email. Ask for a yes.

- One community: `skool_create_post` with `community`, `title`, `content`, `label_id`, and any of `media`,
  `video_links`, `poll_options`, `notify_all`.
- Several: `skool_multi_post` with `communities` (slugs), `title`, `content`, `label_ids`
  (`{ "<slug>": "<label id>" }` for communities with several categories), and the same extras. It reports the
  result per community.

## 5. Report and follow up

Show the result per community. Check it landed with `skool_list_posts` (`community`, `sort: "newest"`). Offer to
pin it to the top of the feed with `skool_pin_post` (`community`, `post_id`), after a yes. For the same message on
the socials, offer `/schedule-post`.
