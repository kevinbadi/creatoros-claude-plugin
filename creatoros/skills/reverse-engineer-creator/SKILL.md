---
name: reverse-engineer-creator
description: "Study one creator's best videos and return their formula: the formats they repeat, their hooks with examples, pacing and edit, on-screen text, captions and what to avoid. Use when the user names a creator and says reverse engineer them, what's their formula, why does this account keep going viral, or study @handle. Ends with a playbook built from that creator's top videos, with the evidence."
metadata:
  version: "1"
  group: "Scrolly"
  title: "Reverse Engineer a Creator"
  beta: "true"
---

# Reverse Engineer a Creator

A Scrolly study on one creator: it finds their best-performing shorts, watches them frame by frame and writes the
formula as a playbook.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## 1. Pin down the creator

Get the @handle (and the platform, TikTok by default). Ask what the user wants out of it: the edit (`goal:
"editing"`, the default: 3 to 5 editing styles and the tools to recreate each) or the whole marketing approach
(`goal: "marketing"`: formats, hooks, topics, funnels, competitors).

Check `scrolly_studies` first: a ready study of this creator from the last few weeks can be reused.

## 2. Start the study

Confirm, then call `scrolly_study_create` with:

- `kind: "creator"`, `subject` = the @handle and name.
- `queries`: up to 6 phrases that find their videos and the clip pages reposting them (the handle, their name,
  their recurring series names).
- `goal`, and `format` (`short` default, `long` for a YouTube creator, `written` for an X or Threads writer).
- `watch_limit`: 8 (default; 2 to 12). `search_days` default 90. No follower ceiling: big accounts count.
- `teach_smarty: false` unless this creator is in the user's own niche and they want Smarty to learn from it.

Up to 5 studies a day.

## 3. Wait, and do the agent's part if asked

`scrolly_study_get` with `study_id` shows the status (queued, searching, watching, awaiting_agent, writing,
ready, failed) and what it is doing.

If it reaches `awaiting_agent` (no AI key in Smarty Keys), you do the watching and the writing: follow
the `scrolly-agent` skill (load it with `skills_get`). `scrolly_pending` lists the videos
(`scrolly_watch_video`, then `scrolly_submit_analysis`), then the study with its `inputs`; write the playbook per
`playbook_rules` and send `scrolly_submit_playbook` with `study_id` and `playbook`.

## 4. Report the formula

From `scrolly_study_get` once ready:

- **Summary:** their formula in two sentences.
- **Formats:** each with layout, length and why it works.
- **Hooks:** the patterns, with their own examples.
- **Edit:** pacing, captions, effects, audio. For an editing study, each style with what an AI editor can do and
  what the creator must provide.
- **On-screen text, post captions, avoid.**
- **Evidence:** the videos behind each claim, with views and links (credit the creator).

Offer `/steal-this-edit` to hand a style to Clippy, `/make-one-like-this` on their best video, or `/hook-bank`.
