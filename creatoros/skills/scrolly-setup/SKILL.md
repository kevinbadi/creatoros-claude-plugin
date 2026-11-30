---
name: scrolly-setup
description: "Set up Scrolly, the doomscroller, from a plain description of your niche: the TikTok searches it runs, the follower ceiling that keeps it on small accounts that went viral, how far back it looks and how often it searches. Use when the user says set up Scrolly, find viral videos in my niche, what should Scrolly watch, or change my Scrolly topics. Ends with Scrolly watching the right searches and the first search on its way."
metadata:
  version: "1"
  group: "Scrolly"
  title: "Scrolly Setup"
  beta: "true"
---

# Scrolly Setup

Scrolly searches TikTok on a schedule, keeps small accounts whose videos beat their size, watches each one closely
and adds it to a For You feed. This skill gives it the right searches.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## 1. Read what is there

1. `scrolly_get`: current topics, learned searches, `max_followers`, how often it searches, the last search, the
   feed counts and today's usage against the daily caps.
2. `smarty_get`: the brand's pitch, pillars, audiences (with the words they use) and topics to avoid. This is the
   niche when the user hasn't described one.

If Smarty is empty and the user gave no niche, ask one question: "What do you make, and who is it for?"

## 2. Write the topics

Draft up to 10 search phrases, written the way the audience types into TikTok, not the way a brand describes
itself:

- Good: "gym bro humor", "meal prep for beginners", "ai side hustle", "golf swing tips".
- Bad: "fitness content strategy", "our brand's offering".
- Mix the core niche, two or three adjacent angles the audience also watches, and any pillar from Smarty.
- Leave out anything in Smarty's topics to avoid.

## 3. Pick the limits

- `max_followers`: default 30000. Lower (10000) for a crowded niche full of big accounts; higher (100000) for a
  small niche where few accounts exist. Small accounts that go viral show what the format did, not the fame.
- `search_days`: default 30. Use 7 to 14 for fast trend niches (gaming, news, memes), 90 for evergreen ones.
- `every_hours`: 6 to 168, default 24. Daily is right for most; every 6 to 12 hours only for fast trends (each
  search counts against the daily cap shown in `scrolly_get`).

## 4. Confirm and save

Show the list of topics and the three limits, and say this replaces the current topic list. On a yes, call
`scrolly_settings_update` with `topics`, `max_followers`, `search_days`, `every_hours` (and `enabled: true` if it
was paused). Do not change `brain` unless the user asks.

New topics are searched within a minute.

## 5. Report

Say what Scrolly now watches and when it searches next. If the owner has no AI key in Smarty Keys, say the close
watching of each video waits for their own agent (`scrolly_pending`, the `scrolly-agent` skill).

Offer `/doomscroll` to run a search right now and see the outliers.
