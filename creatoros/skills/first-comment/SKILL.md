---
name: first-comment
description: "Post with a first comment: a comment the account adds right after the post publishes, usually holding the link (LinkedIn and Instagram, where links in captions hurt reach or don't work), extra hashtags or a call to action. Works on Instagram, Facebook, LinkedIn, YouTube and Threads, and on TikTok as a pinned comment. Use when the user says put the link in the first comment, add a first comment, pin a comment, or link in comments. Writes the comment, confirms, and posts or schedules."
metadata:
  version: "3"
  group: "Posty"
  title: "First Comment"
---

# First Comment

Publish a post and have the account comment on it right away, so the link sits one tap under the post instead of
in the caption.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## Where it works

- Instagram, Facebook, LinkedIn, YouTube, Threads: yes.
- X: no first comment. Creator OS also can't post a reply thread on X, so for X put the link in the post itself
  or leave X out of this post.
- TikTok: no automatic first comment, but the account can comment on its own video once it's live and **pin** it
  to the top (step 5). TikTok comments don't make links clickable, so use it for the call to action ("DM me APP"
  for the Chatty funnel, or "link in bio").

Why it helps: links aren't clickable in Instagram captions, and LinkedIn tends to show posts with outside links to
fewer people. A link in the first comment is clickable on LinkedIn, Facebook, YouTube and Threads. On Instagram
comment links aren't clickable either, so there the first comment is better used for a keyword ("comment GUIDE")
or hashtags, with a comment-to-DM automation sending the link.

## 1. The post

1. `list_accounts` for the target networks (`account_ids` where a network has several accounts).
2. Media if any: `upload_media_from_url` (`url`) or `create_upload_link` then `get_upload` (`upload_id`).
3. Read `smarty_get` for the voice and the offer links (offers carry their URL and DM keyword).

## 2. Write the comment

Short and specific, e.g. "Full guide here: https://..." or "Grab the template: https://...". When an offer from
Smarty matches the post, use its tracked link (`offers[].trackedUrl`, e.g. go.creatoros.ca/skool/yourgroup) with
`?s=first-comment` added. Any other link: `links_create` makes a tracked one that names the site it goes to. Either
way the user sees the clicks later in `links_stats`.

## 3. Confirm, then post

Show the caption, the first comment, the networks (and that X / TikTok get no comment) and now or the time. On a
yes, `create_post` with `platforms`, `content`, `media`, `first_comment`, `account_ids` if needed, and
`schedule_at` + `timezone` to schedule.

## 4. Check

`get_post` (`post_id`) to see each platform's status. Comments on the post: `list_comments` with `post_id` and
`account_id`.

Creator OS can pin a Facebook post (not a comment) with `api_request` `POST /v1/posts/{post_id}/pin`, after a yes.

## 5. Pin it on TikTok

Only once the TikTok video is published (`get_post` shows it live):
1. `reply_to_comment` with `post_id`, the TikTok `account_id` and `message` = the comment, and no `comment_id`
   (that makes a top-level comment from the account).
2. `list_comments` with `post_id` and `account_id`: find that comment's `cmt_` id (the account's own, newest).
3. `pin_comment` with `post_id`, `comment_id` and `account_id`. It's pinned to the top. `unpin_comment` undoes it.

Pinning needs the TikTok account connected through TikTok's current login: an older connection answers an error,
and reconnecting TikTok fixes it. Other networks can't pin comments; there the user pins it in the app.

## 6. Report

One line per network: posted or scheduled, with the link, and where the first comment went. For Instagram, offer
the comment-to-DM automation (`create_automation`) so people commenting the keyword get the link by DM.
