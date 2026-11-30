---
name: billi-clone-engine
description: "Avatar quote + song drop (9:16): your HeyGen avatar speaks a breakup / self-worth verdict on a split screen (avatar on one half, b-roll that changes in the pauses on the other, one-word captions on the split line), then a 0.4 s crossfade into your song's drop beat-cut over your b-roll under the soft lyric block, ending mid-line so it loops. Includes the verdict script formula and 10 per-account variations. Use for avatar quote videos that cut to your song, an AI-clone version of a breakup podcast edit, or variations of one take for several accounts."
metadata:
  version: "1"
  group: "Editing"
  title: "Avatar Quote + Song Drop"
  beta: "true"
---

# Avatar Quote + Song Drop

Your HeyGen avatar (a clone of you or of your artist, with their consent) says one breakup / self-worth line
for 10-15 s on a split screen, then the video crossfades into your song's drop over beat-cut b-roll. Same drop,
lyric block and audio method as the `artist-breakup-engine` skill, which this one reuses (song config, mix,
captions, b-roll pools, looks).

## Setup (once)

This skill runs on your own machine with your own agent (Claude Code or any agent that can run a shell). Its
scripts live in the Creator OS editing pack:

1. If `${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}/skills/billi-clone-engine` doesn't exist, call the Creator OS MCP
   tool `editing_pack` (or `GET https://mcp.creatoros.ca/v1/skills/editing-pack` with your Creator OS API key). It
   returns a download link and the install command: download the zip and unzip it into that folder.
2. Once per install, from the pack root: `bash setup.sh` (needs ffmpeg, Python 3 and Node 20+; it installs the
   Python requirements and downloads the public models and sound effects the pack doesn't ship).
3. Run every command below from the pack root: `cd "${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}"`.

Needs the `artist-breakup-engine` and `moto-heartbreak-edit` skills installed too (same pack), plus `numpy` and
`opencv-python-headless`.

## What you need

- **Your HeyGen avatar** and its voice: the HeyGen MCP connector (renders on your plan credits) or
  `HEYGEN_API_KEY` (bills HeyGen's separate API wallet). If the avatar is someone else (your artist), they must
  have consented to the clone (HeyGen's own verification covers it for a digital twin).
- **Your song**, set up once as a song config: `work/breakup/config/songs/<song-id>.json`, then
  `python3 skills/artist-breakup-engine/tools/song_prep.py --song <song-id>` (see that skill: `song_in` on the
  drop's first lyric word, `song_out` on a line's last word, an instrumental for the bed).
- **Your b-roll**: a folder of heartbreak / mood clips you shot or licensed (`work/avatar-quote/broll/`,
  sub-folders = scenes, "night" in a name = NEON pass). No burned-in text.

## Make the take (HeyGen)

**Mode A: two photo-avatar looks** (straight to camera + looking away), one voice take:

1. HeyGen `create_speech` with your voice and `withTimestamps: true` -> save `original_words` as `words.json`.
2. `create_video_from_avatar` TWICE with the same `audioUrl`, one per look, `aspectRatio 9:16`, `fit cover`,
   `resolution 1080p`. Same audio = identical timing, so the cuts between looks are free. Photo looks that leave
   a white canvas above the shot are fine: `clone_edit.py` measures that canvas per look and replaces it.

**Mode B: one digital-twin take** (a verified HeyGen digital twin, e.g. a landscape selfie-style podcast shot
with a mic in frame): `create_video_from_avatar` with `script` + your voice, `engine {"type": "heygen-avatar-6"}`
(Avatar 6 Pro), `aspectRatio 16:9`, `resolution 1080p`, and a `motionPrompt` that scripts gaze and hands per
line. **Gaze rule:** eye contact with the lens from the first word through the whole opening line (~3 s); the
look-away only comes after that, mid-line; back to the lens for the payoff. Write it in that order:
"From the very first word and for the whole opening line he holds direct, steady eye contact with the camera
lens ... Only after that, during <middle line>, he briefly glances down and away ... On the final sentence he
looks straight into the lens ...", plus "slow, small, natural movements only" and a hand flat on the chest on
the payoff. Motion is prompt-driven (no keyframes), so **check frames at 0 / 1 / 2 s before editing**.

**Blink check:** motion prompts don't control blinking, and a blink on the first word means frame 0 of the reel
has the eyes shut (a re-render often blinks on the same frame). If frame 0 has closed eyes, trim the picture by
1-2 frames onto an open-eyed frame and leave the audio alone (the worst case is two frames of lip sync).

Cost: mode A spends ~2x the speech length (two renders), mode B one render.

## Edit it

```bash
# mode A
python3 skills/billi-clone-engine/clone_edit.py --camera work/avatar-quote/takes/camera.mp4 --away work/avatar-quote/takes/away.mp4 \
    --words work/avatar-quote/takes/words.json --slug remember-who-you-are --song <song-id> --broll work/avatar-quote/broll

# mode B (twin): avatar under the split, or on top with --head-top
python3 skills/billi-clone-engine/clone_edit.py --twin work/avatar-quote/takes/twin.mp4 --script "<exact script>" \
    --slug remember-who-you-are --song <song-id> --broll work/avatar-quote/broll [--head-top] [--crop x,y,w,h]
```

Output: `work/avatar-quote/<slug>-<stamp>/edit.mp4` + `caption.txt` (`CLONE_ENGINE_WORK` moves the folder).
`--script` times the words by transcribing the take and keeps your script's spelling and punctuation, so sentence
ends drive the cuts. Other flags: `--look <name>` (an account look), `--speed 1.03` (whole edit at this rate,
audio tempo-matched), `--seed N`.

## The edit

- **Act 1, split screen.** The avatar half: mode A cuts camera -> away -> camera, **one whole sentence per
  look**, multicam-style with **J-cuts**: the next sentence's first word(s) start on the outgoing look and the
  picture follows ~0.25 s in, at a gap between words. Never less than 1.1 s on a look. Mode B is the whole
  continuous take (the twin looks away and back by itself).
  The other half: a b-roll background (never a shot the drop uses, day shots first), eased push-in, darkened
  toward the split with a soft vignette, that changes in the SILENCE between sentences, so it leads the camera
  cut and the two never land on the same frame (a split edit, not a slideshow).
- **Captions:** one word at a time, CapCut-style pop, centred ON the split line; the first word is on screen from
  frame 0.
- **Opens on the first word** (40 ms lead): no dead air, video and audio start at 0.
- **The drop:** a 0.4 s crossfade on the drop's first lyric word, beat cuts of your b-roll (NEON on night shots),
  the soft lyric block, ends on the drop's last word. Full-bleed 9:16 after the drop.
- **Split geometry:** mode A splits at the lower of the two measured white canvases. Mode B splits at 800 px with
  the avatar below; `--head-top` puts the avatar on TOP at 45% of the frame and the b-roll on the remaining 55%
  (a 45-55 split; ~60-40 reads as the avatar hogging the frame), with the captions on the split.
- **Twin crop:** the crop window is derived from the band's aspect, full height, centred on the head (measured on
  the take, or `--head-cx`), never hard-coded, because a fixed window squashes the head the moment the band
  height changes. Once you like a framing, lock it per avatar setup with `--crop x,y,w,h` (1920x1080 pixels):
  the classic framing puts the top of the head (or headphones) right ON the split line, no headroom, centred a
  touch off the head so a gesturing hand still reads.
- **Audio:** the take's voice over your instrumental lowered to 0.55, then the full song from the cut, -16 LUFS.
- **Footage ships as shot:** no grain, denoise or sharpen on the avatar.

## Writing the line: the verdict formula

The whole act 1 is ONE paragraph of plain spoken English, **30-44 words** (10-15 s; ~2.99 words a second worst
case), in three beats:

1. **The hook.** One sentence, the very first thing said: **no preamble** ("one piece of advice...", "here's the
   thing", "if you're going through..." all burn seconds before the thesis lands). A verdict straight to the
   viewer, second person, present tense, never a question, about the listener, never the speaker's own story.
   Six proven shapes:
   - **Distinction**: two things the viewer thinks are one thing, pulled apart. "You can miss the feeling but
     don't miss the person." (the strongest by far)
   - **Verdict**: name a behaviour, then rule the person out for it. "Someone who won't commit to you but wants
     unlimited access to you is not someone you should want to be with."
   - **Now**: a present-tense truth about what they're doing RIGHT NOW. "The person you are missing right now is
     making a conscious decision to no longer have you in their life."
   - **Prescription**: a counterintuitive instruction framed as the kind thing. "The kindest thing you can do is
     leave them alone."
   - **Flat**: a flat verdict, then a sentence that refuses to soften it. "What they did was best for them. And
     that's it."
   - **Absolute**: an absolute reinforced by one word. "Revenge is never worth it. Ever."
2. **The concession.** Starts with "And I know": admit what the viewer feels or wants to do right now. The hook
   asserts, the concession disarms; skip it and the hook reads as scolding.
3. **The turn.** Two short sentences that reframe it and land on an **antithesis** closer, one half inverting
   the other ("don't get even, get your life back").

Rules: no swearing, slang spelling, hashtags, emojis, quotation marks, stage directions or dashes of any kind.
Topic: romance, dating, breakups, moving on, loyalty, self-worth in relationships. Use other people's monologues
for IDEAS only and never reuse a phrase of more than 4-5 words.

**Keep every script unique** (check each new one against every script you've written before):
a first-4-content-word opening never used before; low overall similarity to any past script; no 5-word run
shared with a past script; rotate the hook shape (not one of the last 3) and the theme (not one of the last 8:
commitment, missing them, closure, chasing, standards, revenge, silence, self-worth, moving on, loyalty,
settling, apology, going back, timing, jealousy); a concession line present; 30-44 words.

## 10 variations (one per account)

Posting one file to several accounts gets it flagged. `variations.py` renders 10 versions of one twin take,
avatar on top, each with its own caption font / colour / density, grade and saturation, playback rate 1.00-1.05
(audio tempo-matched) + a shorter tail, its own b-roll draw, mirror on every other one, and a faint noise bed:

```bash
python3 skills/billi-clone-engine/variations.py --twin work/avatar-quote/takes/twin.mp4 --script "<exact script>" \
    --slug remember-who-you-are --song <song-id> --broll work/avatar-quote/broll [--crop x,y,w,h] [--only 3,7]
```

Writes `work/avatar-quote/variations/<slug>/v01-...mp4` to `v10-...mp4`. Give each account its own variation;
rotate which variation an account gets from take to take so no account repeats a look back to back and no two
accounts share one in a slot. Past 10 accounts, add rows to `VARIATIONS` (looks from
`skills/artist-breakup-engine/engine/looks.py`) rather than reusing one.

## Post (only when the creator says so)

Upload each file (MCP `upload_media_from_url` or `POST https://mcp.creatoros.ca/v1/media?filename=...` with
`CREATOROS_API_KEY`), then MCP `create_post` / `POST /v1/posts` per account (`account_ids`, `post_type:
"short_video"`, the caption from `caption.txt`). Mark it as AI-generated on every network that has the flag
(TikTok's AI label, YouTube `containsSyntheticMedia`): it's an avatar. Space accounts several minutes apart
with a random offset and shuffle the order per take, so nothing uploads at the same moment.

## Examples

Example 1: one twin video
User says: "Make an avatar quote video that drops into my song"
Actions: write a 30-44 word verdict script, render the twin take with the gaze-rule motion prompt, check frames
0 / 1 / 2 s, then `clone_edit.py --twin ... --script ... --song <song-id> --broll ...`.
Result: `work/avatar-quote/<slug>-<stamp>/edit.mp4`.

Example 2: variations
User says: "I need versions for my 10 pages"
Actions: `variations.py --twin ... --slug ...`, review, then schedule one per account on approval.

## Troubleshooting

Error: `no white canvas found above the shot`
Cause: mode A with looks that have no white canvas.
Solution: use mode B (`--twin`) for a plain take, or re-render the looks.

Symptom: the head is squashed or cut in the twin band
Solution: lock a crop with `--crop x,y,w,h` (window aspect = the band's: 1080 wide x band height), or pass
`--head-cx` when face detection picks the wrong spot.

Symptom: the reel opens with the eyes closed
Solution: the blink check above (trim the picture 1-2 frames, keep the audio).

Error: `no song config at ...`
Solution: set up the song with the artist-breakup-engine's `tools/song_prep.py`.

Symptom: the lyric block or the drop lands early
Solution: fix `song_in` and the song's `.words.json` by ear (see the artist-breakup-engine skill).
