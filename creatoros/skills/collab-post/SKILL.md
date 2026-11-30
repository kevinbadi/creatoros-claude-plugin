---
name: collab-post
description: "Post an Instagram Collab: one post that shows on the user's profile and on up to 3 collaborators' profiles, sharing views, likes and comments. Use when the user says collab post, invite a collaborator, post this with @brand, co-author this Reel, or put this on both our profiles. Checks the collaborators, explains how the invite works, confirms and posts or schedules it."
metadata:
  version: "1"
  group: "Posty"
  title: "Invite a Collaborator"
---

# Invite a Collaborator

An Instagram Collab post appears on the user's profile and on each collaborator's once they accept, so both
audiences see it and the numbers are shared.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## How it works (tell the user)

- Up to 3 collaborators, by Instagram username, without the @.
- Each must be a public Business or Creator account. Private or personal accounts can't be invited.
- Instagram sends each one an invite when the post publishes. The post shows on their profile only after they
  accept it in the Instagram app. Until then it lives on the user's profile only.
- Works on feed posts, carousels and Reels. Not Stories.
- It's Instagram only: other networks in the same post are posted normally, without collaborators.

## 1. Check the account

`list_accounts` with `platform: "instagram"`. No Instagram account: offer `get_connect_link` (`platform:
"instagram"`). Several Instagram accounts: ask which one (`account_ids`). `get_account_health` with its
`account_id` to be sure it can post.

## 2. The collaborators

Ask for the usernames (up to 3). Ask the user to confirm each is a public Business or Creator account and that the
partner expects the invite. There is no tool that checks an account type for you, so don't claim it was checked.

## 3. The post

1. Media: `upload_media_from_url` (`url`) or `create_upload_link` then `get_upload` (`upload_id`). One video for
   a Reel, or up to 10 images for a carousel.
2. Caption: if you write it, read `smarty_get` for the voice. Mentioning the partner in the caption is normal.
3. Optional: `instagram` `{ userTags: [...] }` to tag people in the photo (images need x / y from 0 to 1),
   `instagram_location_id` for a place tag (ask the user for the Facebook Page id; there is no search).

## 4. Confirm, then post

Show: account, collaborators, caption, media, post type, and now or the scheduled time. On a yes, `create_post`
with `platforms: ["instagram"]` (plus others if wanted), `content`, `media`, `collaborators` (the usernames),
`account_ids` if needed, and `schedule_at` + `timezone` to schedule (leave out to publish now).

## 5. Report

`get_post` with the `post_id`: show the status and link. Remind the user that each collaborator has to accept in
the Instagram app before it appears on their profile. Offer `/postanalytics` in a few days to see how it did.
