---
name: moto-heartbreak-edit
description: "Build the two-act moto heartbreak vertical short (9:16, ~20 s): a relatable heartbreak hook line in the top bar over a letterboxed POV motorcycle ride with a word-by-word captioned heartbreak voiceover, then your song drops into beat-cut flashbacks between her and the ride with lyric captions, ending mid-line so it loops. You bring the song, the voiceovers and the footage. Use for a motorcycle / heartbreak edit, a POV rider breakup video, or to promote a song with a daily network of these posts."
metadata:
  version: "1"
  group: "Editing"
  title: "Moto Heartbreak Edit"
  beta: "true"
---

# Moto Heartbreak Edit

A proven short-form format for promoting a song: a heartbreak monologue over one long POV motorcycle ride, then
the song drops and the edit cuts on the beat between "her" flashbacks and fast rides, under the lyrics. The
engine (`templates/moto_engine.py`) is pure ffmpeg + libass, deterministic for a given seed.

**Learn the grammar; never repost someone else's footage.** Everything on screen and in the mix is yours or
licensed: your song, your voiceovers, your footage.

## Setup (once)

This skill runs on your own machine with your own agent (Claude Code or any agent that can run a shell). Its
scripts live in the Creator OS editing pack:

1. If `${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}/skills/moto-heartbreak-edit` doesn't exist, call the Creator OS MCP
   tool `editing_pack` (or `GET https://mcp.creatoros.ca/v1/skills/editing-pack` with your Creator OS API key). It
   returns a download link and the install command: download the zip and unzip it into that folder.
2. Once per install, from the pack root: `bash setup.sh` (needs ffmpeg, Python 3 and Node 20+; it installs the
   Python requirements and downloads the public models and sound effects the pack doesn't ship).
3. Run every command below from the pack root: `cd "${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}"`.

Extra: `librosa` (beat tracking) and a Whisper install for word timings (the pack's `lib/words.py` is used
automatically; `openai-whisper` is the fallback). Optional: `demucs` to split your song into an instrumental.

## What you bring

| input | what | where |
|---|---|---|
| **Your song** | the track this campaign promotes, as an audio file, plus the exact lyric line of the drop | `work/<project>/song.m4a` |
| **Instrumental** (optional, better) | the song without vocals for the act-1 bed: your stem, or `demucs --two-stems=vocals song.m4a` | `work/<project>/song-instrumental.m4a` |
| **Voiceovers** | first-person heartbreak monologues, real human voice (yours or a voice actor's, with rights). The engine uses the LAST ~10 s of each | `work/<project>/vo/*.wav` |
| **Act-1 rides** | long POV motorcycle clips (rider's view over the tank), fast and open: freeway / highway / coastal at speed through traffic, 11.5 s or more each | listed in `bank.json` `act1` |
| **Drop rides** | 2-8 s POV ride chunks, fast with traffic, day and night | `bank.json` `ride` (+ `night`) |
| **"Her" shots** | 2-8 s flashback shots of the girl he lost (smiling, hair in the wind, beach, looking back, couple moments), footage you shot or licensed, face clearly visible | `bank.json` `her` |

Optional: `hooks.json` (copy `skills/moto-heartbreak-edit/assets/hooks.json`, the starter hook / CTA / hashtag
lists), `accounts.json` (your posting accounts, for the per-account network edits), and
`CREATOROS_API_KEY` to schedule posts.

## 1. The numbers (measured on the format's top videos; hit these)

| metric | references | target |
|---|---|---|
| length | 17-24 s (21 s typical) | ~20 s |
| act 1 (talk) / act 2 (drop) | ~12-13 s / ~8 s | ~11 s / ~8.7 s |
| cut every (median) | 0.67 s (0.67-1.08) | ~0.6 s |
| something new lands every | 0.55-1.1 s | ~0.55 s |
| face on screen | 2-12% | ~5% |
| near-static > 2 s | none | none |
| VO pace | 135-193 wpm, 0 pauses > 0.35 s | gaps tightened to 0.25 s |
| loudness | -17 to -24 LUFS | -16 to -19 LUFS |

Scene detection reads act 1 as ONE 13-17 s shot. That is the style (one long POV ride under the talk), not a
measuring error. All the cutting happens after the drop.

## 2. Structure (every video, same skeleton)

| time | act | what |
|---|---|---|
| 0 to ~11 s | **1. The talk** | Hook line in the top black bar. ONE long POV ride letterboxed in a 4:3 band. Heartbreak VO, captioned 1-2 words at a time. |
| ~11 s to end | **2. The drop** | The song drops on its first lyric word. Cuts on every beat, alternating **her** (flashbacks) and **ride** (night POV, headlights, traffic, city lights). Lyric captions. The hook text fades out with the transition. |
| end | loop | Cut mid-lyric on the drop's last line, no outro, no CTA card: the loop restarts on the hook. |

**VO scripts** (act 1): first person, 25-35 words, ~10-13 s after tightening. Two winning forms:
- **Q&A interrogation**: "Are we dating? No. Are we talking? I don't know. Do we talk? Yes. Do I like them? Yes.
  Do they like me? I hope so. Do I have a chance? Probably not."
- **Hard truth**: "When a girl cries over a guy, she truly loved him. But when a guy cries over a girl, he's never
  going to love like that, ever again."
A winning VO can be reposted with new footage and win again; keep your best performers in rotation (`vo/index.json`
with views biases the daily pick toward them).

**Hook lines** (top bar, lowercase-ish, ends in ":" or 💔): "the hardest pill I had to swallow this year:", "POV:
The art of waiting 💔", "POV: you're in the talking stage 💔", "Please listen to this..", "You need to hear
this...". Post caption: "repost if u relate 💔 #motorcycledits #relationship". `assets/hooks.json` has 45 more.

## 3. Devices (engine: `templates/moto_engine.py`)

| Device | Engine | When |
|---|---|---|
| Letterbox band 1080x808 at y=555, black bars | `BAND_Y`, `BAND_H` | the whole video (frame "band") |
| Hook line, white SemiBold, centred y=416 in the top bar, colour emoji | `title_png` (PIL: libass can't draw emoji) | act 1, fades out over the transition |
| Captions: 1-2 words max, pop on onset (110% -> 100% in 0.10 s); emotional keywords (`EMO_WORDS`) slam 122% with a bounce in heartbreak red #FF3B5C; band mode y=921 | `chunk_events` + `pop_tags` + `build_ass` | every VO word / lyric |
| Beat cuts: every beat of the drop, snapped to the 30 fps grid, every shot an exact frame count | `beat_markers` + `plan_beats` | act 2 (default `flow: "beats"`) |
| her / ride alternation, random in-clip offsets, never the same file twice in a row, only clips long enough for their slot | `pick_clips` | act 2 |
| Lyric fix (Whisper mishears sung lyrics) | `fix_lyrics` with your `lyrics` line | act 2 |
| VO window: the last ~10 s of the voiceover, cut on sentence starts | `vo_window` | always |
| VO tightening (gaps > 0.3 s squeezed to 0.25 s) | `tighten_vo` | always, before Whisper |
| VO processing: impact words +4 dB, echo throw, sub boom | `process_vo` | act 1 |
| NEON pass on night rides | `NEON` + spec `night` | night shots |
| Crossfade act 1 -> drop | `transition` | the drop |
| Light grade (contrast 1.06, saturation 1.08) | `grade` in `render` | all footage |

## 4. Text

- **Captions:** CapCut's "Classic" look by default (free Montserrat Bold match, `caption_font: "classic"`):
  sentence case, white, 4 px black outline + soft shadow, the same pop and red keywords. `caption_font:
  "luckiest"` = Luckiest Guy caps with a 10 px stroke. Never more than 2 words; a short word (<= 3 letters) pairs
  with its neighbour; punctuation or a > 0.3 s gap ends a chunk.
- Hook line: the native "typed on TikTok" look, small, white, in the caption font, drawn with PIL for colour emoji.
- libass sizes by line height (TikTok Sans 1.36 em, Luckiest Guy 1.226 em, Montserrat 1.562 em), PIL by em.
- No em / en dashes on screen (`clean()` scrubs every text source).

## 5. One frame shape, one audio method

- **ONE frame shape for the whole video.** A video that starts 4:3 with black bars can't jump to full screen at
  the cut. `frame: "band"` (default): every shot, act 1 AND the drop, in the same 4:3 band at y=555, captions at
  one height (y=921). `frame: "full"`: everything 9:16. Band mode is sharper when your sources are landscape.
- **Audio, the CapCut method (`bed_style: "under"`, default):** the song's beat + vocal is cut right before the
  drop's first lyric and placed AT the transition; the instrumental is extended back from the transition to the
  start of the video and simply LOWERED under the voice (`bed_gain` 0.55, ~9 dB under the VO; quieter is nearly
  inaudible because pre-drop instrumentals are soft). No low-pass, no ducking, no fade: at the cut it runs
  straight into the full song. `bed_style: "muffled"` = a low-passed, ducked bed instead.
- **No transition sound effects** by default (`transition_sfx: true` brings back the riser + drop boom). The
  impact-word sub booms in the VO stay.

## 6. The drop

- **Timing:** `song_in` = the exact start of the drop's first lyric word, measured on the isolated vocal (Whisper
  is often a few hundredths early, so lyric words are clamped to the drop). The crossfade STARTS on that word and
  runs `transition_s` (0.4 s) INTO the first drop shot: act 1 is fully on screen until the lyric, the hook text
  fades out over the same 0.4 s. Never let a drop shot appear before the first lyric. The VO tail is trimmed to
  +0.12 s with no gap, so the drop follows the last spoken word almost immediately (~0.2 s).
- **Transition:** `"dissolve"` = a clean crossfade (ffmpeg's "fade"; its own "dissolve" is grainy noise),
  `"swipe"` = slide left. A zoom-punch + flash reads as a diagonal slide: don't.
- **Cut density, CapCut beat modes:** `beat_mode` "beat1" (major markers, slower / smoother cuts) or "beat2"
  (frequent markers, fast TikTok / Reels cuts) + `beat_intensity` 0..1 (CapCut's light .. intense slider). On an
  89 BPM song's 8.7 s drop: beat1 light = 3 cuts (~2.7 s), beat1 strong = 7 (~1.35 s), **beat2 medium = 13
  (~0.67 s, the default)**, beat2 intense = 23 (~0.34 s). An 89 BPM song = a beat every 0.67 s, exactly the
  references' median.
- **Other flows:** `flow: "lyrics"` = one her flashback carries each lyric LINE and the cut to a ride lands ON the
  line's punch word, the last line ends on quick ride cuts into the loop (lines > 3.4 s split at a word).
  `flow: "flashback"`: her shots hold 1.2-1.85 s, then a burst of 1-2 quick rides (0.5-0.85 s). Beats are the
  default; lyrics / flashback are options when the drop needs to breathe.
- **The video must move to the last frame:** clips shorter than their planned slot are never picked, and every
  shot is `tpad`-cloned to its exact length.

## 7. Footage rules

- **Act-1 ride must be FAST and open:** freeway / highway / city or coastal views at speed, lane splitting or
  passing traffic. Never stop-and-go traffic, stop lights or parked cars, never slow empty roads.
- **Drop rides:** fast highway / freeway riding at speed with traffic, day and night. Check every ride clip by eye
  before it enters the bank; a slow or stopped clip kills the drop.
- **Never inpaint over footage** (e.g. to paint out burned-in captions): it morphs details like the tank decal,
  which makes viewers scroll.
- **Her shots must breathe like flashbacks:** sharp, well lit, face clearly visible, romantic / nostalgic
  (smile, hair in the wind, looking back, beach, couple moments). Low-resolution sources render as a sharp band
  over a blurred fill of themselves rather than an upscaled full-bleed.
- Bank size: every video needs 1 act-1 ride + ~13-15 drop shots, so the format eats footage. Chop sources into
  2-8 s chunks and keep enough that renders rotate.

## 8. Make one

1. Set up `work/<project>/` (see "What you bring"). `song.json`:

```json
{"file": "song.m4a", "instrumental": "song-instrumental.m4a",
 "song_in": 36.58, "song_out": 45.2,
 "lyrics": "the drop's exact lyric line, word for word, with its punctuation"}
```

   `song_out` ends ON the last word of a line (8-10 s after `song_in`), so the video loops mid-thought.

2. Write a spec (all keys documented in `templates/render_template.py`):

```json
{
  "out": "renders/edit.mp4", "work": "work",
  "hook": "the hardest pill I had to swallow this year:",
  "vo": "vo/monologue-01.wav", "vo_target": 10.0,
  "song": "song.m4a", "bed_song": "song-instrumental.m4a",
  "song_in": 36.58, "song_out": 45.2, "lyrics": "...",
  "act1_clip": "broll/act1/ride01.mp4", "act1_ss": 0.4,
  "pools": {"her": ["broll/her/her01.mp4", "..."], "ride": ["broll/ride/ride01.mp4", "..."]},
  "night": ["broll/ride/ride07.mp4"],
  "seed": 7, "frame": "band", "caption_font": "classic",
  "flow": "beats", "beat_mode": "beat2", "beat_intensity": 0.5,
  "transition": "dissolve", "transition_s": 0.4, "bed_style": "under", "transition_sfx": false,
  "copy_to": "renders/final.mp4"
}
```

```bash
python3 skills/moto-heartbreak-edit/templates/render_template.py work/<project>/spec.json
```

3. Check against section 1: if the `reverse-engineer` skill is installed,
   `python3 skills/reverse-engineer/scripts/study.py --file work/<project>/renders/edit.mp4`; otherwise at least
   probe the length, look at frames around the drop (`ffmpeg -ss <drop-0.5> -t 1.5 ... frames`) and measure
   loudness (`ffmpeg -i edit.mp4 -af ebur128 -f null -`).

## 9. A daily network (optional)

- **Two unique edits a day:** `python3 skills/moto-heartbreak-edit/scripts/daily.py --project work/<project>`
  (`--count`, `--date`). Each gets its own VO, hook, act-1 ride, picks and seed; VOs cool down 21 days, hooks 10,
  act-1 rides 2. Writes `daily/<date>/<n>/edit.mp4` + `caption.txt` (hook, heartbreak emoji unless the hook has
  one, a CTA, niche hashtags like #motorcycle #breakup).
- **One edit per account:** `scripts/variants.py --project ... --edit <date>/<n> --main <username>`. The main
  account posts the original; every other account in `accounts.json` gets its OWN edit of the same VO + song:
  its own act-1 clip and start, drop clips no other account uses for that original, its own hook and caption, a
  faint noise bed in its own colour and a small level trim (platforms fingerprint audio too). Have at least as
  many act-1 clips as accounts.
- **Automation:** `scripts/auto.py --project ... --main <username>` renders today + 2 days ahead and the
  account edits; add `--post` to schedule through Creator OS (upload with `POST /v1/media`, one `POST /v1/posts`
  per account with its `account_ids`, slots `--slots 12:00,19:00` in `MOTO_TZ`, accounts `--gap 6` minutes apart
  plus jitter). It never posts the original alone: an edit is scheduled only when every account's video is
  ready. Scheduled ids land in `daily/<date>/<n>/posts.json`, so reruns never double-post. Only turn on `--post`
  once the creator has approved the format.

## 10. Don'ts

- No cuts in act 1 beyond one or two POV clips: the long steady ride IS the tension before the drop.
- No frame change at the drop (one shape for the whole video); no hook text after the transition.
- No outro, end card or CTA on screen: ending mid-lyric is what makes it loop.
- No talking head, no narrator on screen (face under 12%, and that's her, not the speaker).
- No pauses > 0.35 s in the VO; no drop shot under 0.5 s or over 0.85 s in a beat flow.
- No text-to-speech voices: synthetic VOs read as robotic in this format. Use a real voice.

## Troubleshooting

Symptom: the drop starts half a second early (you hear the tail of the previous word)
Solution: move `song_in` later by a few hundredths, measured on the isolated vocal; the first drop shot must
land on the first lyric word.

Symptom: the last 1-2 s freeze
Cause: a clip shorter than its slot was given a long lyric line.
Solution: add longer clips to the pool; the engine only picks clips that cover their slot.

Symptom: lyric captions show the wrong words
Cause: Whisper misheard the sung line and `lyrics` doesn't match its word count.
Solution: put the exact line in `lyrics` (same number of words as sung); the engine warns when the counts differ.

Symptom: the act-1 bed is inaudible, or drowns the voice
Solution: tune `bed_gain` (0.55 default). A louder bed needs the instrumental, not the full song.

Symptom: the edit's cuts feel off-beat
Cause: a stale `beats.json` from another song in the work folder.
Solution: delete `work/beats.json` and re-render.
