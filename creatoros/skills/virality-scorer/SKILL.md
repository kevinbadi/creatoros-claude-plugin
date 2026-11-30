---
name: virality-scorer
description: "Score any short video out of 100 for how likely it is to travel with the Creator OS Virality agent: a Clippy clip, an upload, or a TikTok / Reels / Shorts / X link, with a breakdown, a verdict (post, fix first, skip), the fixes and 3 better hooks, then turn the fixes into a re-edit. Use when the user says virality score, will this go viral, score my video, rate this clip, is this ready to post, or /virality."
metadata:
  version: "1"
  group: "Clippy"
  title: "Virality Scorer"
---

# Virality Scorer

The Virality agent watches a finished short (first 3 seconds, frames across it, the words, measured pacing and
sound) and scores its odds of travelling out of 100. It never promises a viral video: it rates the odds and says
what to fix. Clippy scores every clip it makes the same way.

## What you need

- The video: an https URL, a `med_` id, or a TikTok / Reels / Shorts / X link. A file on the user's computer: upload
  it first with `create_upload_link` (then `get_upload` for the `med_` id) or `upload_media_from_url`.
- Optional: the network it's for, its caption and who it's for (better context, better score).

## Steps

1. `virality_score { video_url, platform?, caption?, notes? }`. It returns a check id. Takes about a minute.
2. `virality_get { check_id }` every 20 to 30 seconds until it's done. `virality_list` shows past checks.
3. Read the report:
   - `score` = the sum of seven parts: hook 25 (first 3 seconds: the spoken line, first frame, on-screen text),
     retention 20, topic 15, emotion 15, clarity 10 (makes sense with the sound off), shareability 10,
     platform fit 5. `breakdown` gives each part's score and why.
   - `verdict`: `post` (75 and up), `fix_first` (45 to 74), `skip` (under 45).
   - `hook_analysis`: what the opening does now and its main problem.
   - `improvements`: up to 5 fixes, most impact first, each with `fix`, `why` and `impact`.
   - `better_hooks`: 3 alternative on-screen hooks. `platform_scores`: fit per network.
4. Clippy clips are already scored: `clipper_get_clip { clip_id }` has `virality_score` and the full report. A
   clip with no score yet, or one to check again: `clipper_score_clip { clip_id }`, then `clipper_get_clip` after
   about a minute.
   `clipper_list_clips { sort: "score", min_score }` ranks a run's clips. Autopilots only post clips at or over
   their bar (default 67, see `clipper_autopilot_list`).
5. Turn the fixes into a re-edit (Clippy clips): take the top one or two `high` impact fixes and a `better_hooks`
   line, then `clipper_revise_clip { clip_id, instructions, hook }`, e.g. "Start at 'he never paid me back', cut the
   intro" with the new hook. The clip re-renders and is scored again (if the new score is missing, run
   `clipper_score_clip`); compare with `clipper_get_clip` and keep the better version (the reedit-a-clip skill
   walks through it).
6. Not a Clippy clip: give the user the fixes to make in their editor, then score the new cut again.

## What to tell the user

The score and verdict in one line, the weakest two parts with why, the top fixes in order, the best alternative
hook, and the network it fits best. For `fix_first`, offer the re-edit. Post only on their go (`clipper_post_clip`
or their usual posting flow).

## Common problems

- A long video (20 minutes) is scored as a short anyway and the summary says it needs cutting: clip it first.
- A private or deleted link can't be read: upload the file instead.
- Scores swing a few points between checks: judge by verdict and fixes, not one point.
- A clip picked by the user's own agent carries their score, not the Virality agent's.
