---
name: podcast-gaming-clips
description: "Niche playbook for clipping podcasts and gaming streams with Clippy: which template and design to pick, how speaker tracking, split screens, punch-ins and facecam-over-gameplay work, clip lengths, hook styles and good sources to watch. Use when the user says clip my podcast, clip a Twitch streamer, set up gaming clips, podcast clips look wrong, or which template should I use."
metadata:
  version: "1"
  group: "Clippy"
  title: "Podcast and Gaming Clips"
---

# Podcast and Gaming Clips

Podcasts and gaming streams need different edits. This skill picks the right recipe for each, sets it up on a
one-off run or an autopilot, and explains what the finished clips will look like.

## What you need

- A source: a podcast episode, interview or talk show (YouTube link, upload, any video link), or a Twitch /
  Kick / YouTube gaming stream. Find creators with `clipper_search_creators { network, query }` and their
  videos with `clipper_creator_streams { network, handle }`.
- `clipper_designs` once, to see the templates, caption presets, fonts, styles and layouts.

## Podcasts (template `podcast`, style `podcast`)

- Layout `auto`: the crop follows whoever is talking (mouth movement, held about 2 s so it doesn't jitter).
  When two people trade lines it switches to a split screen; captions sit on the seam between the panels.
- Punch-in (design `punch_in`, on by default): single-speaker shots alternate close and wide about every 3
  seconds at a gap between words, opening on the close shot.
- Length: 15 to 60 s. One complete thought per clip: a hot take, a story with an ending, a heated back and
  forth, a quotable line. Skip ad reads, intros and anything that needs the rest of the episode.
- Hook: a plain intriguing sentence under 10 words, never a fragment ("Serving him won't make him ready").
- Design: `bold_pop`, captions mid-screen. Comedy specials and stand-up: template `comedy` (setup and punchline
  in one clip, end right after the laugh).

## Gaming (template `gaming`, style `gaming`)

- Split: gameplay on top, the streamer's facecam below, captions on the seam while the screen is split. The
  facecam box is found once per run; if it lands wrong, fix it with `clipper_revise_clip { clip_id, boxes:
  { facecam: { x, y, w, h }, gameplay: {...} } }` (fractions of the source frame).
- Layout `full` keeps only gameplay (no facecam); `auto` is right for most streams.
- Length: 15 to 40 s. The streamer's reaction is the clip: chaos, fails, clutch wins, lines to chat. Start a
  beat before the moment, end on the reaction. Name the streamer and the game in the hook.
- Design: `gamer` preset, the hook box up for the whole clip (`hook_seconds: 60`).
- Game audio caveat: under loud game sound or music the transcript catches fewer words, so dead-air cutting
  backs off and clips run on to the end of a sentence rather than go under the minimum length. If captions miss
  words or a clip feels long, revise it with plain `instructions`.

## Steps

1. One video: `clipper_clip_stream { source_url, template: "podcast" | "gaming", clip_count }`. Add `min_s`,
   `max_s`, `design` or `goals` only to change the template's numbers; anything you send wins over it. Poll
   `clipper_get_run { run_id }`.
2. Ongoing: `clipper_autopilot_create { creators: [{ network, handle }], template: "podcast" | "gaming",
   account_ids, virality_threshold, autopost }`. Anything you also send wins over the template. Confirm the
   accounts and whether it should post before creating it.
3. Review: `clipper_list_clips { run_id, sort: "score" }`, `clipper_get_clip` on the best and the weakest, fix
   with `clipper_revise_clip { clip_id, instructions }` ("start on his question", "split screen here").

## Good sources

- Podcasts: shows with two or three hosts on fixed cameras, strong opinions and stories; full episodes, not
  compilations. Interviews with a known guest give the hook a name.
- Gaming: streamers with a visible facecam and a talkative style, big launch days, chaotic multiplayer, GTA RP.
  Quiet focused play clips poorly.

## Common problems

- Wrong person in frame on a podcast: revise with `layout: "speaker"` or set `boxes.face`.
- No facecam detected: use `layout: "full"` or give `boxes.facecam`.
- Hooks too vague: add to `goals` ("name the guest and the topic in the hook").
