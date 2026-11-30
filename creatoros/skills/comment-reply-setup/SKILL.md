---
name: comment-reply-setup
description: "Auto-reply publicly to keyword comments on TikTok, Threads, YouTube and LinkedIn, where networks don't allow a DM to commenters. Use when the user wants comment auto-replies, \"reply to everyone who comments X\", or a comment funnel on TikTok, Threads, YouTube or LinkedIn. Includes the TikTok funnel: the public reply asks them to DM a keyword, and Chatty answers that DM with the link. Ends with the automation live and tested."
metadata:
  version: "1"
  group: "Posty"
  title: "Comment Auto-Reply"
---

# Comment Auto-Reply

On TikTok, Threads, YouTube and LinkedIn a business can't DM a commenter, so the automation replies in public.
For Instagram and Facebook DMs, use `comment-to-dm`. X sends no comment events at all.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## 1. See what exists

`list_automations`. If the account already has one with the keyword, edit it (`get_automation`,
`update_automation`) rather than adding a second.

## 2. Plan the reply

1. `list_accounts` and pick the account (tiktok, threads, youtube or linkedin).
2. Keyword(s), or none (any comment triggers; use `exclude_keywords` to skip spam words).
3. Post: one post (`platform_post_id`, or `post_id` for a post scheduled through Creator OS) or every post.
4. The reply, in the brand voice from `smarty_get`. Public replies can't carry a working link on most of these
   networks, so point people somewhere: "Link's in my bio" or the TikTok DM funnel below. Add 2 or 3
   `comment_reply_variations`: identical replies under every comment look like a bot.

## 3. The TikTok funnel (comment, then DM)

TikTok lets people DM the account, and Chatty can answer DMs there:
1. Public reply: "DM me GUIDE and I'll send it over".
2. `chatty_get`: check `enabled`, `reply_to_messages` and that `platforms` includes `tiktok` (empty = all).
3. Add the keyword: `chatty_update` with `keywords` = the existing list plus `{ keyword: "GUIDE", reply:
   "<the link and a line on what it is>" }` (send the whole list back). Turn on `enabled` /
   `reply_to_messages` if they are off.
4. `chatty_test` with `{ kind: "message", text: "GUIDE" }` and show the reply it would send.

## 4. Confirm, then create

Show: account, post, keywords and `match_mode` (`word` recommended), the reply and its variations, any
`options.commentReplyDelaySeconds`, and for TikTok the Chatty keyword reply. On an explicit yes:
- `create_automation` with `account_id`, `name`, `keywords`, `match_mode`, `comment_reply` (required on these
  networks), `comment_reply_variations`, and the post field.
- Then the `chatty_update` from step 3, if part of the plan.

## 5. Check on it

`automation_logs` with the `automation_id` once comments come in; `chatty_activity` for the DMs Chatty answered.
Pause with `update_automation` `is_active: false` after a yes.
