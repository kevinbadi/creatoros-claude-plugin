---
name: reedit-a-clip
description: "Re-edit a finished Clippy clip by saying what to change in plain words (or setting the cut, hook, layout and design directly), then check the new version against the old one and keep the better. Use when the user says fix this clip, re-edit my clip, start it earlier, cut that part out, change the hook, make the captions bigger, or the clip scored low and needs work."
metadata:
  version: "1"
  group: "Clippy"
  title: "Re-edit a Clip"
---

# Re-edit a Clip

Clippy re-cuts a finished clip from the original video, re-renders it and scores it again. You write notes the way
you would to an editor ("start 3 seconds earlier at the crash, make the captions green") or set fields directly.
Each re-edit replaces the clip's video, so note the old settings first in case the new one is worse.

## What you need

- A finished clip (status `ready`). Find it with `clipper_list_clips` (`sort: "score"`, `run_id`, `min_score`).
- The user's go before re-editing a clip that is already booked or posted.

## Steps

1. `clipper_get_clip { clip_id }`. Read the video, `hook`, `title`, `start_s` / `end_s`, `layout`, `design`, the
   transcript, `virality_score` and the Virality report (`improvements`, `better_hooks`, `hook_analysis`). Write down
   the current start, end, hook, layout and design: that is your way back.
2. Write the notes. One clear change per idea, concrete, with words or seconds from the transcript:
   - Hook: "Use the hook: He bet his car on one putt." Or set `hook` directly. Under 10 words, adds the stake or twist
     the first sentence does not say. Pick one of the report's `better_hooks` when they fit.
   - Start: "Start at 'I have never told anyone this', skip the intro." Never open on filler (so, um, yeah).
   - End: "End right after the laugh, cut the last sentence." End on the payoff, never mid sentence.
   - Cut a middle part: "Cut the tangent about his dog from 'anyway my dog' to 'back to the story'."
   - Captions: "Captions bigger and yellow, 2 words at a time, in the middle." Or send `design` fields
     (`size`, `highlight_color`, `words_per_line`, `position`, `font`, `preset`). See `clipper_designs`.
   - Layout: "Split screen when they argue", "keep the whole frame" (`layout`: `auto`, `speaker`, `split`, `center`,
     `blur`, `full`). Facecam or crop misses: set `boxes` as fractions of the source frame, e.g.
     `{ "facecam": { "x": 0.74, "y": 0.04, "w": 0.24, "h": 0.3 } }`.
   - Extras: "add a GIF when he screams", "cut the dead air".
3. `clipper_revise_clip { clip_id, instructions }`, plus any direct fields (`start_s`, `end_s`, `title`, `hook`,
   `layout`, `aspect`, `boxes`, `design`). Times are seconds in the original video. A clip is 3 to 180 seconds.
4. Poll `clipper_get_clip { clip_id }` every 30 to 60 seconds until `status` is `ready` again. The `edits` list gains
   a new revision and the clip is scored again. If the new `virality_score` is missing or still the old one, run
   `clipper_score_clip { clip_id }` and read it again with `clipper_get_clip` after about a minute.
5. Compare: watch both versions with the user (or compare frames at 1 s and a few seconds in), then the new
   `virality_score` and report against the old ones. Did the hook land in the first 2 seconds? Does it end on the
   payoff? Are the captions readable?
6. Keep the better one. New one wins: done. Old one was better: `clipper_revise_clip` again with the start, end,
   hook, layout and design you wrote down in step 1.
7. Optional: `clipper_rate_clip { clip_id, feedback: "up" | "down", note }` so an autopilot learns what the user likes.

## What to tell the user

The change you asked for, the old and new score, which version you kept and why, and whether it now clears the
autopilot's bar (default 67) to post. Post it only on their go (`clipper_post_clip`).

## Common problems

- `busy` (409): the clip is still rendering. Wait for `ready`, then send the next change.
- `fields_required`: the clip was picked by the user's own agent and no AI key is saved, so notes can't be read.
  Send `start_s`, `end_s`, `hook`, `title`, `layout`, `boxes` or `design` directly, and your new `score` (0 to 100,
  only on clips your agent picked). Or add an AI key in Smarty, Keys.
- `invalid_trim`: start / end are seconds in the source, not in the clip.
- Many changes at once make a worse clip. Change the hook or the cut first, then style.
- A clip your own agent picked carries your score: `clipper_score_clip` gives it a Virality agent score instead.
