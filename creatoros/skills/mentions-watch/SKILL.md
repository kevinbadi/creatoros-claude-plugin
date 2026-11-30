---
name: mentions-watch
description: "Find everywhere the brand was mentioned or tagged in the last 7 days: Instagram captions and comments, posts the account is tagged in, LinkedIn company mentions, Facebook visitor and tagged posts, then draft a reply or a thank-you for each. Use when the user asks who mentioned me, who tagged me, any shoutouts, UGC about my brand, or answer my mentions."
metadata:
  version: "1"
  group: "Chatty"
  title: "Mentions Watch"
  beta: "true"
---

# Mentions Watch

Every shoutout found and answered, so nobody who talks about the brand is ignored.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## 1. Collect

- `inbox_mentions` (Instagram caption and comment tags, LinkedIn organization mentions, last 7 days).
- Instagram posts the account is tagged in: `api_read` `/v1/accounts/{acc_id}/instagram/tags`.
- Facebook Page: `api_read` `/v1/accounts/{acc_id}/facebook-tagged-posts` and `/facebook-visitor-posts`.

## 2. Sort

Customers showing the product (UGC), creators and press, questions and complaints, spam. Show them in that order with
who, where, follower count when known (`instagram_lookup` for an Instagram business account) and a link.

## 3. Reply

Draft a reply for each worth answering, in the brand voice (`smarty_get`): thank customers by name, answer questions,
take complaints to DMs. After the user approves: Instagram and LinkedIn mentions with
`api_request` POST `/v1/inbox/mentions/reply` `{ accountId, mediaId, commentId?, message }`; comments on the brand's
own posts with `reply_to_comment`.

## 4. Use the UGC

For the best customer posts, suggest asking permission to repost (a DM draft), and track a creator's post with
`track_post` to see how it performs.
