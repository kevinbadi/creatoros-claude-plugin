---
name: marketing-plan
description: "Turn a ready Scrolly study into a marketing plan the user can run: the competitors that keep winning, the formats to make (with the numbers behind them), hooks, the audience and their words, topics, comment-to-DM funnels and caption style. Use when the user says give me a marketing plan, what should I post in this niche, who are my competitors, or turn this research into a plan. Ends with a one-page plan and the first week of posts."
metadata:
  version: "1"
  group: "Scrolly"
  title: "Marketing Plan"
  beta: "true"
---

# Marketing Plan

A marketing study already holds the research. This skill turns it into a plan for this brand.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## 1. Find the study

`scrolly_studies`: pick the newest `ready` study on the user's niche. Prefer one with goal marketing.

- None ready: offer `/research-niche` with `goal: "marketing"` and stop until it is ready.
- Only an editing study: its formats and hooks still help, but competitors, audience, topics and funnels will be
  thin. Say so and offer a marketing study.

`scrolly_study_get` with `study_id`: the playbook and every studied video with its breakdown.

## 2. Read the brand

`smarty_get`: the pitch, offers (with links and DM keywords), audiences, voice, pillars and topics to avoid. The
plan must sell what the brand actually sells, in its voice. If Smarty is empty, say the plan will be generic and
offer `/smarty-brand-kit` first.

## 3. Build the plan

Use only what the study and Smarty hold. Every number (views, followers, outlier multiples) comes from the study's
videos; never estimate one.

1. **Competitors:** the playbook's `competitors` (handle, platform, followers, why they keep winning) with a link.
2. **Formats:** 3 to 5 to make, each with layout, length, why it works and the study videos that prove it.
3. **Hooks:** the patterns plus 8 to 12 examples rewritten for this brand's offers and voice.
4. **Audience:** who they are, pains, wants, objections and the words they use (study plus Smarty's audiences).
5. **Topics:** what to talk about, minus Smarty's topics to avoid.
6. **Funnels:** for each offer with a link, a comment-to-DM keyword and the post type that feeds it. Comment-to-DM
   sends a DM on Instagram and Facebook only; elsewhere point to the link in bio.
7. **Captions:** the style, hashtags and two examples.
8. **Avoid:** what the study says fails.

## 4. First week

Turn it into 5 to 7 posts: day, platform, format, hook, topic and the funnel it feeds. Ask what they can film
versus what Clippy can clip.

## 5. Report

One short headline, then the sections above. Offer:

- `/make-one-like-this` on the study's best video.
- `/hook-bank` for the full swipe file.
- `smarty_learn` with `notes` holding the audience and topics, so every agent writes with them (confirm first;
  studies made with `teach_smarty` already did this).
