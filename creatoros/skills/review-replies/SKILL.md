---
name: review-replies
description: "Answer every Facebook Page review (recommendation) in the brand's voice: thank the happy ones, own and fix the unhappy ones, never argue. Use when the user says reply to my reviews, answer my Facebook reviews, I got a bad review, or manage my recommendations."
metadata:
  version: "1"
  group: "Chatty"
  title: "Review Replies"
  beta: "true"
---

# Review Replies

Every review gets a reply that sounds like the owner on a good day.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## 1. Read them

`list_accounts` for the Facebook Pages, then `inbox_reviews` per Page (newest first). Mark which already have a
reply and which recommend or don't recommend.

## 2. Draft replies

`smarty_get` for the voice, FAQs and rules. Rules for every reply:
- Use their first name, mention something specific they said, two or three sentences.
- Positive: thank, add one detail ("glad the 6am class fits your mornings"), invite them back.
- Negative: thank them for saying it, own it without excuses, offer a fix and a direct way to reach a person. Never
  argue, never share private details, never offer refunds unless the rules say so.

## 3. Post after approval

Show every draft; the user approves or edits. Then `api_request` POST `/v1/inbox/reviews/{reviewId}/reply`
`{ accountId, message }`. A reply to change: DELETE the same path, then post the new one.

## 4. Follow up

Unhappy reviewers: offer to draft a DM so the fix happens in private. Recurring complaints go to the user as one
line each: that's the real report.
