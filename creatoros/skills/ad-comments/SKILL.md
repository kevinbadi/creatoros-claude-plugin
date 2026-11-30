---
name: ad-comments
description: "Read, answer and moderate the comments people leave on Meta and TikTok ads. Use when the user asks about comments on their ads, wants to reply to ad comments, or wants spam and abuse hidden. Sorts comments into questions, buying intent, objections, praise and spam, drafts replies in the brand's voice, and replies or hides only what the user approves."
metadata:
  version: "1"
  group: "Ads"
  title: "Ad Comments"
  beta: "true"
---

# Ad comments

Ad comments are often buyers asking questions in public. Unanswered ones cost sales, and spam under an ad hurts it.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>`.

## 1. Collect

`ads_list_ads` for the live ads on Meta and TikTok, then `ads_list_ad_comments` with each `ad_id` (start with the
ads that spent the most).

## 2. Sort

Group every comment: question, buying intent, objection or complaint, praise, spam or abuse. Questions and buying
intent first.

## 3. Draft replies

`smarty_get` for the voice, offers, FAQs and links. Draft a short public reply for each question, buying-intent
comment and objection: answer the question, point to the offer when it fits, never argue. Praise gets a short
thank you or nothing. Show every draft and ask which to send.

## 4. Act on what's approved

- Meta: reply with `reply_to_comment`, hide spam with `hide_comment` (the regular inbox tools).
- TikTok: `ads_request` POST `/v1/ads/{adId}/comments/{commentId}/reply` with the text, or
  `/v1/ads/{adId}/comments/{commentId}/hide`.

Hide spam and abuse; don't hide honest criticism (reply to it instead). Report what was answered and hidden, and
any question that came up 3+ times, which belongs in the ad copy or Smarty's FAQs.
