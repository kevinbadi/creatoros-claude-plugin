---
name: clippy-own-agent
description: "Run Clippy with your own agent picking the moments instead of an AI key: read each waiting video's transcript, pick the best moments with a 0-100 score, and send them so Creator OS cuts, captions, renders and posts them. Use when the user says pick my clips, check clips waiting on me, run Clippy without an AI key, clip with my own Claude, or set up a scheduled task to keep picking."
metadata:
  version: "1"
  group: "Clippy"
  title: "Clippy on Your Own Agent"
---

# Clippy on Your Own Agent

With no AI key saved (or `brain: "agent"`), Creator OS still downloads and transcribes every video, then waits for
your agent to pick the moments. You send the picks with a score; Clippy cuts, captions, renders and (on autopilots)
posts the ones at or over the bar. The alternative is an AI key in Smarty, Keys: then Clippy picks by itself.

## What you need

- A run or autopilot on `brain: "auto"` with no AI key, or `brain: "agent"` (`clipper_clip_stream`,
  `clipper_autopilot_create`). Several workspaces: `workspaces_list`, then pass `workspace` to each tool.

## Steps

1. `clipper_pending`. Each run has its rules (`clip_count`, `min_s`, `max_s`), goals, the autopilot's posting bar,
   what it learned, any campaign brief or Scrolly playbook, plus the picking `rules`. Read them all. Empty: done.
2. `clipper_get_transcript { run_id }`. Lines are `[start-end] text` in source seconds. Long streams: read in parts
   with `from_s` / `to_s` (an hour at a time).
3. Pick up to `clip_count` moments. What makes a great one:
   - It stands alone for someone who never saw the video: a setup and a payoff (a story, a hot take, a funny
     exchange, a shocking fact, a heated moment, a huge reaction on a stream).
   - The first 2 seconds are the hook: a claim, a stake, a question, a number. Never filler, greetings or context.
   - It ends right after the payoff lands (the punchline, the laugh, the conclusion), never mid sentence.
   - Length inside `min_s` to `max_s` after drops; shorter is better (20 to 40 s unless the story needs more).
   - No overlaps, no two clips on the same point, no sponsor reads or dead air. Follow the brief and playbook.
4. Score each 0 to 100 honestly on the Virality rubric (hook 25, retention 20, topic 15, emotion 15, clarity 10,
   shareability 10, platform fit 5). Most moments land 45 to 75. A score at or over the bar means it posts, so
   never inflate it.
5. `clipper_submit_picks { run_id, clips }`, each clip `{ start, end, title, hook, reason, score, start_words,
   end_words }`. `start_words` / `end_words` are the exact first and last 4 to 8 words from the transcript, so cuts
   land between words. Optional: `drops` (up to 3 middle cuts: `{ start_s, end_s, first_words, last_words }`),
   `fixes` (`{ heard, correct }` for misheard names), `gifs` (`{ at, query }`). `hook` is under 10 words, a plain
   intriguing sentence. Nothing worth clipping: send `clips: []` with a `reason` to close the run.
6. `clipper_get_run { run_id }` until the clips are `ready`. Check the best and weakest with `clipper_get_clip`.

## Keep it running (scheduled task)

Set a scheduled task in the user's agent (in Claude Code, `/schedule` or `/loop`) every 2 to 3 hours with:

> Check Creator OS for clips waiting on me: call clipper_pending. For each run, read the transcript with
> clipper_get_transcript, pick the strongest self-contained moments that follow the run's rules, goals and brief
> (hook in the first 2 seconds, a clear payoff, inside min_s and max_s), score each 0-100 honestly, and send them
> with clipper_submit_picks. Then tell me what you picked and the scores.

## What to tell the user

Runs picked, the moments with their scores and hooks, which clear the bar (those post on autopilot pages), and
that an AI key in Smarty, Keys would let Clippy pick by itself with no scheduled task.

## Common problems

- `not_awaiting_picks`: the run was already picked or cancelled. Move on.
- A clip came out short or cut mid word: `start_words` / `end_words` didn't match the transcript exactly. Copy them.
- Re-editing an agent-picked clip with no AI key: send fields directly (see the reedit-a-clip skill).
