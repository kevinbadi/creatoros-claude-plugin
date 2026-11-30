---
name: comment-cleanup
description: "Clean up the comment sections: find spam, scams, trolls and abuse on recent posts, hide or delete them, block repeat offenders on a Facebook Page, approve or reject held YouTube comments, pin the best comment and like the good ones. Use when the user says clean up my comments, hide spam, get rid of trolls, scam comments, or moderate my comments."
metadata:
  version: "1"
  group: "Chatty"
  title: "Comment Cleanup"
  beta: "true"
---

# Comment Cleanup

Tidy every recent post's comments with the user approving each removal.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## 1. Find the posts

`list_posts_with_comments` (recent first; `since` for a window). For each, `list_comments`.

## 2. Sort the comments

- **Remove**: spam, scam links ("DM me to earn"), impersonators, slurs, harassment.
- **Watch**: rude but on topic. Leave them unless the user says otherwise.
- **Highlight**: the best questions and praise.

Show the Remove list grouped by post, with the reason per comment.

## 3. Act on what the user approves

- Hide (reversible, they still see it): `hide_comment`. Delete (gone): `delete_comment`, only on an explicit ask.
- Facebook repeat offenders: `facebook_blocked_users` with `action: "block"` and their `psid` / `user_id`.
- YouTube held comments: `comment_actions` with `action: "moderate"`, `moderation_status` `published` or `rejected`
  (`ban_author` for repeat spammers).
- Pin the best comment per post (`pin_comment`) and like good ones (`comment_actions` `like`).
- Questions in the comments: draft answers (`reply_to_comment`) in the brand voice from `smarty_get`.

## 4. Prevent it

Suggest a keyword auto-reply or comment rule for what keeps coming back (`comment-reply-setup`, `automation-rules`
with a `comment.received` trigger that notifies the user).
