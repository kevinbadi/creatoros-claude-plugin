---
name: reaction-ugc
description: "Beat-synced reaction meme ad for your product or app: a reaction clip in slo-mo with a vague hook, then your product's screen-recorded B-roll with reveal text, then payoff text (and a finale line that names the product), all cut to the beat grid of your sound and checked by a vision QA gate. Posts through Creator OS to TikTok, an Instagram Reel (or feed carousel), a YouTube Short with a royalty-free bed, and Facebook. Use to build, dry-run or post a reaction UGC / reaction meme video or tune its rotation banks (angles, hooks, clips, b-roll)."
metadata:
  version: "1"
  group: "Editing"
  title: "Reaction UGC Reel"
  beta: "true"
---

# Reaction UGC Reel

## Setup (once)

This skill runs on your own machine with your own agent (Claude Code or any agent that can run a shell). Its
scripts live in the Creator OS editing pack:

1. If `${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}/skills/reaction-ugc` doesn't exist, call the Creator OS MCP
   tool `editing_pack` (or `GET https://api.creatoros.ca/v1/skills/editing-pack` with your Creator OS API key). It
   returns a download link and the install command: download the zip and unzip it into that folder.
2. Once per install, from the pack root: `bash setup.sh` (needs ffmpeg, Python 3 and Node 20+; it installs the
   Python requirements and downloads the public models and sound effects the pack doesn't ship).
3. Run every command below from the pack root: `cd "${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}"`.

Someone reacts in disbelief, then real app footage shows what they found. A passive ad format: the "discovery" IS
the story, your product is the punchline.

## What you need

Put these under `work/reaction-ugc/` (paths are set in the template, see below):

| Folder | What | Notes |
|---|---|---|
| `clips/` | **reaction clips**, 1080x1920 `.mp4`/`.mov`, a few seconds each | a person (real, with their consent, or AI-generated, e.g. with the `reaction-clip-prompts` skill) going from calm to shocked / mad / embarrassed |
| `broll/` | **screen recordings of your product**, 1080x1920 | one per claim the angles make (`home-screen.mov`, `main-feature.mov`, `results.mov` in the starter template) |
| `sounds/` | **your sounds** (`.m4a`/`.mp3`) | trending sounds you are allowed to use on TikTok/Instagram; each is used once until you pin a winner with `--sound` |
| `stills/` | only for the legacy `--cards` format | `before.png`, `after.png`, `final.png` |

Keys:
- `ANTHROPIC_API_KEY` (optional, your key): runs the vision QA gate and finds each clip's reaction window. Without it
  the reaction window is a heuristic (or your own `<clip>.window.json` = `{"start": 0.9, "peak": 2.4}`), the QA frames
  are written for you to judge, and `--publish` needs `--qa-ok`. `REACTION_QA_MODEL` picks the model.
- `CREATOROS_API_KEY` (`cos_live_...`): for `--publish`. Uploads go to `POST /v1/media`, posts to `POST /v1/posts`.

The template `skills/reaction-ugc/templates/reaction.json` is a starter: copy it to `work/reaction-ugc/reaction.json`,
set `product`, and rewrite the angles in your own words, then pass `--template work/reaction-ugc/reaction.json`.

## Critical

- **No em/en dashes or `---`/`--` in on-screen text** (they read as AI). The render-time sanitizer in
  `scripts/reaction-ugc.js` (`deEmoji`) must stay intact; scrub any new text source.
- **No emoji in hook / card / reveal / payoff / label banks** (ffmpeg drawtext renders them as boxes); emoji belong in
  captions.
- **Reaction palette: shocked / mad / embarrassed only, NEVER smiling or laughing** in reaction clips (AI video drifts
  toward smiles; check the end frames). No fire gags, no force-fed food.
- **Every publish goes through the QA gate.** A blocked QA keeps the draft and posts nothing.
- **The hook stays VAGUE**: it never names the product, a feature or a price ("OMG I CANT BELIEVE THIS"). The b-roll
  and the caption carry the answer. The QA gate fails a hook that answers the mystery.
- **YouTube never gets the trending sound** (Content ID takedowns): it gets its own render with a royalty-free bed from
  `skills/reaction-ugc/assets/yt-beds/`. If that render fails, YouTube is skipped.
- **AI-generated people must be disclosed.** If your reaction clips are AI-made, turn on the AI-generated label for the
  TikTok and YouTube posts (TikTok bans accounts for undisclosed realistic AI people). Post those networks from the
  Creator OS app or the advanced `/v1/posts` form with the label set, or label them in the network's app.
- **The product footage ships as shot**: no grain, denoise, sharpen or re-grade over your screen recordings.

## The pieces (beat-aligned, default)

| # | piece | beats | source |
|---|-------|-------|--------|
| 1 | reaction clip + vague hook text | trimmed to whole beats | rotates through `clips/` (least recently used first) |
| 2 | app B-ROLL + reveal text ("an app that does the boring part for you") | 2 | `broll/`, `angles[].broll` picks which |
| 3 | B-roll continuing (or `payoff_broll`) + payoff text ("this saves me hours every day") | 2 | text swaps at the beat boundary |
| 4 | finale over the results footage: one line that names the product ("{product} changed my life") | 4 | `mega_payoffs`, `finale_broll` |

The 3-beat text path: credibility hook ("ive been doing this for 4 years and ive just found this...") -> plain-language
reveal -> personal-benefit payoff. The hook stays vague on the clip; the b-roll answers it.

**Timing rules** (in `buildVideo`):
- The reaction clip plays in **slo-mo (~2x)** from just before the reaction begins (the calm lead-in is trimmed) to
  the **peak** (never the aftermath), snapped to whole beats and never longer than 5 s on screen.
- Each text window is floored to `beats.min_text_seconds` (3 s, rounded up to whole beats) so it's readable on fast
  sounds. Consecutive windows on the same file continue the footage instead of restarting it.
- The BPM comes from the sound (dependency-free onset autocorrelation, folded into 80 to 160); every cut lands on the
  beat grid; the sound plays across the whole video with a 0.5 s fade-out. Typical output ~9 to 14 s.
- Hook text: bold white, outlined, block DEAD CENTER of the screen. Reveal/payoff text: white on a solid black box,
  dead center (reads best over app footage).

Legacy formats: `--cards` = the old 5-still deck (card -> before -> after -> final); an angle without `broll` falls
back to a single reveal still. `--teaser` = pure reaction with no reveal (A/B tests only).

## Performance learnings

- **Reaction + reveal >> pure reaction.** A reveal-style clip got 400+ TikTok views where pure reactions got 0 to 1.
  TikTok buries pure reactions (Instagram punished them less). So the reveal is the default and `--teaser` is for A/B
  tests only.
- Cycle the WHOLE clip bank before any repeat (least recently used). Promote clips that win once the numbers confirm.
- A demo that flashes by is unreadable: keep the 3 s text floor.

## Rotation banks (`reaction.json`)

The reaction stays constant; the **feature angle** varies. `angles[]` = each angle with paired `{hook, card}` lines,
matched captions (`captions.instagram` / `captions.tiktok`, so the caption always talks about what the video shows),
`reveal`, `broll`, `payoff`, `payoff_broll`. Rotation seed = `dayIndex x 8 + slot`: the angle cycles fastest, the line
advances once per full angle cycle, so every pair runs before a repeat. `vague_hooks` (+ `vague_hooks_female` /
`vague_hooks_male` with `--voice female|male`) feed the on-video hook; `mega_payoffs` feed the finale. `{product}` in
any text is replaced with `--product`. `first_comment` (optional) is posted as the first comment on Instagram,
YouTube and Facebook (put your link there; IG comment links aren't tappable, YouTube and Facebook's are).

## Run it

```bash
node skills/reaction-ugc/scripts/reaction-ugc.js --template work/reaction-ugc/reaction.json --product "My App"              # dry run: builds the video for review
node skills/reaction-ugc/scripts/reaction-ugc.js --template work/reaction-ugc/reaction.json --product "My App" --publish    # go live
# options: --clip <name-substring>  --sound <file|url>  --angle <id>  --hook "<text>"  --voice female|male|any
#          --slot N (several runs a day get different combos)  --platforms tiktok,instagram  --cover <png>
#          --ig-carousel (IG feed carousel: video + stills)  --cards  --teaser  --out-dir <dir>  --qa-ok
```

Output lands in `work/reaction-ugc/out/<date>-s<slot>-reaction-<clip>/`: `reaction-reel.mp4`, `meta.json` (captions,
the picks, the post ids once live), `qa/` (the judged frames + `checklist.txt`) and, on publish,
`reaction-yt-safe.mp4`. Sound and clip usage are recorded in `work/reaction-ugc/out/state.json`, only when something
went live.

To schedule it yourself (e.g. twice a day), run it from your own scheduler with `--publish --slot N`, one slot number
per run of the day.

## Distribution (through Creator OS)

- **TikTok**: video post, sound baked in (Creator OS adds TikTok's consent flags).
- **Instagram**: a single-video Reel with your `--cover` (a proper cover field, never a still baked into the first
  frame); `--ig-carousel` posts a video-first feed carousel instead.
- **YouTube Short**: <3 min 9:16, the royalty-free-bed render, title from the TikTok caption's first line.
- **Facebook**: video post.
- One network failing never stops the others; the run fails only when nothing posted. Networks not connected in the
  workspace are reported.

## Examples

Example 1: Review first
User says: "Build a reaction UGC video for my app but don't post it yet"
Actions:
1. Run the dry-run command with your template and `--product`.
2. Watch `reaction-reel.mp4`, read the captions in `meta.json`, check `qa/`.
Result: a beat-synced video + meta, nothing published.

Example 2: Force an angle
User says: "Do a reaction video about the results screen"
Actions:
1. Run with `--angle results` (and `--clip <name>` for a specific clip).
2. Check the reveal/payoff text windows match the b-roll in the QA frames.
Result: a video whose reveal and caption both talk about results.

Example 3: Post without an Anthropic key
User says: "Post today's reaction video"
Actions:
1. Dry run, then open `qa/frame-*.png` and judge them against `qa/checklist.txt`.
2. If every rule passes, re-run with the same `--slot`, `--clip`, `--sound` and `--angle` plus `--publish --qa-ok`.
Result: posted to every connected network in the list.

## Troubleshooting

Error: `[QA] BLOCKED: N failure(s)` (draft kept for review)
Cause: the vision judge found an assembly problem (missing reveal, clipped text, a phone in the selfie clip).
Solution: inspect the draft, fix the clip/angle/b-roll, rerun. Nothing was published.

Error: `[QA] not judged: re-run with --qa-ok ...`
Cause: no `ANTHROPIC_API_KEY`, so the gate needs your verdict.
Solution: judge the frames in `qa/`, then re-run with `--qa-ok`.

Error: `No sound: pass --sound <file|url> or drop audio files in ...`
Solution: add sounds to `work/reaction-ugc/sounds/` or pass `--sound`.

Warning: `every sound has been used once, reusing the least recent ...`
Solution: add fresh sounds to keep the one-use rule.

Error: `No reaction clips in ...` / `b-roll <file> missing in ...`
Solution: add the clip / screen recording, or point `clips_dir` / `broll_dir` / `broll` in your template at them.

Error: `Unknown angle '<id>' (ids: ...)`
Solution: use one of the ids printed in the error.

Error: `all platforms failed: ...`
Cause: every network errored (not connected, a disconnected account, a read-only key).
Solution: read each error; reconnect the account on the Creator OS Connect page. One landed network counts as success.
