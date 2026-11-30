---
name: hook-bank
description: "Build a swipe file of every winning hook in the workspace's Scrolly research, grouped by type (question, bold claim, visual surprise, story open, list, reaction and more), each with the exact words, what we see, the second it lands and the views behind it. Use when the user says give me hooks, hook ideas, a swipe file, what hooks work in my niche, or show me the best openers Scrolly found. Ends with a grouped hook bank and hooks rewritten for their brand."
metadata:
  version: "1"
  group: "Scrolly"
  title: "Hook Bank"
  beta: "true"
---

# Hook Bank

Every hook Scrolly has studied in this workspace, in one place, sorted by type and proof.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## 1. Gather the hooks

1. `scrolly_feed` with `filter: "all"`, `limit: 50`; keep paging with `offset` = `next_offset` until it runs out
   (stop at 200 videos). Leave out skipped videos unless the user wants them.
2. Each card's breakdown carries the hook: its type, what we see, hear and read, why, and `hook_s`. Call
   `scrolly_get_video` with `video_id` only for a card whose hook is missing details.
3. `scrolly_studies`, then `scrolly_study_get` for each ready study: the playbook's `hooks` (patterns and
   examples) and the studied videos' breakdowns.

If there is little to work with, say how many videos and studies you found and offer `/doomscroll` or
`/research-niche`.

## 2. Group and rank

- Group by the hook type the breakdowns use. Merge near duplicates; don't invent types.
- Inside a group, rank by `outlier_x` (views against the creator's usual), then views. Mark the ones the user
  liked or marked "make".
- A group needs at least two videos to be called a pattern; one-offs go under "Singles".

## 3. Write the bank

For each group:

- **The pattern** in one line, and when it works (from the breakdowns' `why`).
- **The hooks**, each: the exact spoken words and on-screen text, what we see, the second it lands, @creator,
  views, `outlier_x` and the link. Numbers only from the tools.

Then the playbook hook patterns from studies, with their examples, under each study's subject.

## 4. Make them theirs

`smarty_get` for the voice, offers and audience words. Rewrite the top 10 hooks for this brand: same type and
shape, their topic and voice. A plain intriguing sentence, never a fragment or a headline. No em dashes.

## 5. Report

The bank, grouped, then the 10 rewrites. Offer to save it as a markdown file if your client can write files,
`/make-one-like-this` on the strongest one, or `/trend-report` for what's rising.
