---
name: artist-breakup-engine
description: "Breakup podcast + song drop vertical video (9:16) for a music artist: the artist says a breakup line in a podcast-style talking head (a real clip, or their own cloned voice lip-synced onto their real footage), then a crossfade on the drop's first lyric into a beat-cut b-roll montage under your song with soft accumulating lyrics, ending mid-line so it loops. Consent-gated: it refuses any artist without a signed release. Use to promote your song with breakup-quote edits, to render one of these videos, or to set up an artist and a song for them."
metadata:
  version: "1"
  group: "Editing"
  title: "Breakup Podcast + Song Drop"
  beta: "true"
---

# Breakup Podcast + Song Drop

A song-promotion format: **act 1** is the artist in a wide podcast shot saying one breakup line (10-15 s),
**act 2** is your song's drop over beat-cut heartbreak b-roll with the lyrics building on screen. The line
earns the stop, the song carries the payoff, the montage makes the connection.

What it needs from you: **your artist** (you, or an artist who signed a release), **their footage**, **your
song**, and **your b-roll**. Nothing here ships with anyone's voice, face, song or footage.

## Setup (once)

This skill runs on your own machine with your own agent (Claude Code or any agent that can run a shell). Its
scripts live in the Creator OS editing pack:

1. If `${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}/skills/artist-breakup-engine` doesn't exist, call the Creator OS MCP
   tool `editing_pack` (or `GET https://api.creatoros.ca/v1/skills/editing-pack` with your Creator OS API key). It
   returns a download link and the install command: download the zip and unzip it into that folder.
2. Once per install, from the pack root: `bash setup.sh` (needs ffmpeg, Python 3 and Node 20+; it installs the
   Python requirements and downloads the public models and sound effects the pack doesn't ship).
3. Run every command below from the pack root: `cd "${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}"`.

Extra Python: `librosa numpy pillow requests opencv-python-headless` (+ `demucs` for voice cloning from mixed
audio, `anthropic` if Claude writes the lines, `mediapipe` for the lip-based caption height). The engine also
uses `skills/moto-heartbreak-edit/templates/moto_engine.py` (captions, beat plan, Whisper words), so keep both
skills installed.

## Keys (your own accounts)

| key | for |
|---|---|
| `FISH_API_KEY` or `ELEVENLABS_API_KEY` | the artist's voice clone + speech (only for lip-synced lines) |
| `SYNC_API_KEY` | lip-sync (sync.so) of the new line onto the artist's real footage |
| `CREATOROS_API_KEY` | uploads footage + speech so the lip-sync API can fetch them, and posting |
| `ANTHROPIC_API_KEY` | optional: Claude writes new lines (`generate_clip.py --write`) |

Keys can live in `<pack root>/.env.local` (shell exports win).

## The working folder

Everything the engine reads and writes lives in `work/breakup/` under the folder you run from
(`BREAKUP_ENGINE_HOME` overrides it):

```
work/breakup/
  config/artists/<artist-id>.json     # the artist: name, consent_ref, voice_id, voice_provider
  config/consent/<artist-id>.json     # the signed release record (the gate reads it)
  config/songs/<song-id>.json         # your song: file, drop window, lyrics (+ beat / word caches)
  footage/                            # the artist's real wide talking clips
  broll/                              # your act-2 b-roll (sub-folders = scenes)
  out/<job>/                          # clip.mp4 + clip.json (act 1), edit.mp4 + caption.txt (finished)
  work/  data/                        # intermediates, the local SQLite job / cost log
```

## Rules that are not negotiable

- **Consent first.** `engine/consent.py` refuses to render any artist whose config has no valid `consent_ref`
  covering `voice_clone` AND `likeness_lipsync`. It raises, it doesn't warn. Never loosen it: add the signed
  release and point the config at it. If the artist is you, you still write the record.
- **No fabricated people.** The person on screen is the person in the artist config. Never point this at
  footage of anyone who hasn't signed.
- **Rights on every input.** The artist's footage, your song and every b-roll clip must be yours or licensed.
  Unknown source = unusable. No b-roll with burned-in text added after filming (film subtitles, watermarks,
  handles, app UI): it reads as someone else's caption under the lyric block.
- **Only one shape ships:** act 1 lip-synced (or the artist's real words) -> your b-roll under your song. No
  other lane.
- **Nothing posts without approval**, and **every post carries the AI label** (`engine/distribute.py` sets it
  unconditionally on lip-synced videos).

## Set up an artist (once)

1. **Consent record** `work/breakup/config/consent/<artist-id>.json`:

```json
{"status": "approved", "artist": "Your Artist", "signer": "Your Artist", "signed_at": "2026-12-01",
 "scopes": ["voice_clone", "likeness_lipsync", "ai_disclosure"],
 "document": "config/consent/<artist-id>-release.pdf",
 "grant": ["voice_clone: clone the signer's voice and synthesize new lines in it",
           "likeness_lipsync: modify video of the signer so their mouth matches synthesized speech",
           "ai_disclosure: publish with a platform AI-generated label"],
 "limits": ["No use outside the artist's own accounts", "Revocable in writing"]}
```

   Check it (from the pack root): `PYTHONPATH=skills/artist-breakup-engine python3 -m engine.consent --artist <artist-id>`.
2. **Artist config** `work/breakup/config/artists/<artist-id>.json`:
   `{"name": "Your Artist", "consent_ref": "config/consent/<artist-id>.json", "voice_id": "", "voice_provider": "fish"}`
3. **Voice clone** from 30-60 s of the artist talking alone (clean speech, no host, no music):

```bash
python3 skills/artist-breakup-engine/tools/clone_voice.py --source work/breakup/footage/interview.mp4 --artist <artist-id> --length 45
# already-isolated speech: add --no-demucs; force ElevenLabs: --provider elevenlabs
```

   Fish is tried first and it falls back to ElevenLabs on its own when Fish can't mint a model. Paste the
   printed `voice_id` (and `"voice_provider": "elevenlabs"` if it fell back) into the artist config. Listen to a
   test line before trusting it: a bad clone poisons every video.
4. **Footage**: wide, seated, podcast-style clips of the artist really talking: **head AND shoulders in frame,
   a mic in frame whenever possible** (talking into a mic performs far better), one person on screen, face
   about 8-22% of the frame height, at least 1-2 s longer than the line. Cut long recordings into clips with
   `tools/cut_clips.py --source <recording> --out work/breakup/base-clips`, then set `actively_speaking: true`
   (and `mouth_obstructed`) on each clip in `clips.json` after checking it by eye: lip-sync fails on static or
   listening footage.

## Set up your song (once)

`work/breakup/config/songs/<song-id>.json`:

```json
{"title": "Your Song", "file": "../../songs/your-song.m4a", "instrumental": "../../songs/your-song-instrumental.m4a",
 "song_in": 36.58, "song_out": 45.2,
 "lyrics": "the drop's exact lyric, word for word, phrases separated by commas or ? or .",
 "montage_tags": ["heartbreak", "longing"],
 "beat_grid": "<song-id>.beats.json", "lyric_words": "<song-id>.words.json"}
```

- `song_in` = the exact start of the drop's first lyric word, measured on the isolated vocal (Whisper is often
  a few hundredths early; starting early lets the previous word's tail bleed in). `song_out` = the end of a
  lyric line ~8-10 s later, so the video ends mid-thought and loops.
- `instrumental` = your stem or `demucs --two-stems=vocals` output; it's the bed under act 1. Without it the
  full song is used.
- Then: `python3 skills/artist-breakup-engine/tools/song_prep.py --song <song-id>`. It writes the beat grid, an
  LRC skeleton, and `<song-id>.words.json` (every sung word of the drop with its time and its phrase). When
  Whisper's word count doesn't match your lyric the times are spread evenly: correct them by ear.

## Make one

**1. Act 1 (lip-synced line)**

```bash
python3 skills/artist-breakup-engine/generate_clip.py --list                       # the 30 fixed lines + est. length
python3 skills/artist-breakup-engine/generate_clip.py --artist <artist-id> --quote 12 --base-clip work/breakup/footage/wide-01.mp4
python3 skills/artist-breakup-engine/generate_clip.py --artist <artist-id> --text "your own line" --base-clips work/breakup/base-clips/clips.json
python3 skills/artist-breakup-engine/generate_clip.py --artist <artist-id> --write --base-clip ...   # Claude writes one
```

Stages: consent gate -> TTS in the artist's voice -> both files uploaded through Creator OS (`POST /v1/media`) ->
sync.so lip-sync (model routed by footage: obstructed mouth or a lot of head motion gets the stronger model) ->
`work/breakup/out/<job>/clip.mp4` + `clip.json`. `--dry-run` checks everything without spending.

Or skip it: a **real** clip of the artist saying a line works as act 1 as-is (`--clip` below).

**2. The finished edit**

```bash
python3 skills/artist-breakup-engine/song_edit.py --job <job-id> --song <song-id> --broll work/breakup/broll
python3 skills/artist-breakup-engine/song_edit.py --clip work/breakup/footage/real-line.mp4 --song <song-id> --broll work/breakup/broll
```

Output: `work/breakup/out/<name>/edit.mp4` + `caption.txt` (the line, cut on a word boundary, + 🥀).
Options: `--act1-full` (full-bleed act 1), `--blur-fill` (blurred surround instead of black), `--seed N`
(pin the montage), `--look <name>` (a variant look, below), `--quote "..."` (fix act-1 caption spelling).

## The edit (what song_edit.py does)

| part | what |
|---|---|
| act 1 | the clip in a **1:1 band** in the 9:16 frame (band at y=420, 1080 tall), black above and below. The band's top edge sits **right on the top of the head**, never the frame centre: a centred crop cuts the head off, a face-box estimate leaves dead air. The head top is MEASURED: the set is still and the person isn't, so the topmost row with real motion inside the face's columns is the top of the hair (works on a black backdrop and a bright wall alike). The Haar face box is a floor (hair and hats sit ~half a face-height above it) and 26 px of air always stays above the head. Captions: ONE word at a time, white, soft halo, **no box**, right under the lower lip. |
| burned-in marks | the lip-sync API stamps its logo top-right (x 843-1059, y 21-77 at 1080 wide), and sources can carry channel branding. `overlay_boxes()` finds them like the head top: a patch that's bright, sharp and perfectly still for the whole clip is a graphic. Top strip only and size-capped, so a backdrop sign or a shirt print is never smeared. A mark at the very top is **cropped out** by starting the band under it, because `delogo` smears a big bright corner mark. |
| cut | a 0.4 s crossfade starting ON the drop's first lyric word. **The frame doesn't change**: the aspect ratio stays uniform for the whole video. |
| act 2 | your b-roll, a cut on **every beat** of the drop (~0.65 s at ~90 BPM), one pool per scene so it never cuts from a scene back to itself, NEON on night clips. Every shot is re-framed into the same band (letterboxed sources are cut to their real picture first). Lyrics: the **soft lyric block**, lowercase, wide word gaps, 3 words a line, revealed word by word, cleared at each sung phrase. Ends on the drop's last word: no outro, it loops. |
| audio | the CapCut method: the clip's voice over the instrumental lowered to 0.55, then the full song from the cut, -16 LUFS. |

**B-roll:** a folder (`--broll work/breakup/broll`), sub-folders are scenes, "night" in a file or folder name
turns on the NEON pass; or a bank JSON `[{"path", "scene", "night", "crop"}]`. Heartbreak b-roll works best:
a couple's moments, someone alone at night, city lights, rain, drives, all shot or licensed by you. Keep it
clean (no burned-in text) and deep enough that montages rotate (~13 shots per video).

**Fonts:** `assets/fonts/` holds every face a look may name, each verified to resolve: libass substitutes
Helvetica **silently**, so a typo ships a wrong-font render with no error. `CapCut Classic Bold` IS Montserrat
Bold under a renamed family, which is why the real Montserrat sits beside it as `MontserratReal-Bold.ttf`; don't
"deduplicate" them.

## Act-1 lines that work

- 10-15 s total, worst case priced at 2.99 words a second (`ACT1_MAX_SECONDS`, default 15): ~44 words max.
  A line that would overrun gets a warning; don't make it, the song cut is what the video is for.
- Open ON the verdict: no preamble ("one piece of advice..." burns 4 s before the thesis lands). Second person,
  present tense, never a question, about the listener, not the speaker. Then a concession ("And I know it
  hurts...") and a turn that closes on an antithesis ("don't get even, get your life back"). The
  `avatar quote + song drop` skill (`billi-clone-engine`) has the six proven hook shapes.
- `ACT1_HOOK` puts a fixed opener in front of every fixed line if you want one.
- Original wording only: never a song lyric, a movie line, or another creator's words. `--write` (Claude)
  enforces max 22 words, at most one emotion tag, no dashes, and dedupes against everything the artist said
  before. `QUOTE_SEED_FILE` = a text file of monologues you may use as IDEAS (blank-line separated); any 6-word
  overlap with the seed is rejected.

## Variants: one edit per account (optional)

Posting the same file to several accounts gets it flagged as a duplicate. `--look <name>` re-renders the same
line and song with one of 29 looks from `engine/looks.py`:

| axis | how it varies |
| --- | --- |
| colour | 10 grades: warm, cool, bleach, deep, sepia, noir, fade, punch, dusk, clean |
| fonts | CapCut Classic Bold / SemiBold, TikTok Sans, Luckiest Guy, Anton, Oswald, Montserrat |
| aspect | act-1 band 1080 / 1008 / 960 / 912 tall (clamped to the source: a band taller than the clip fails) |
| b-roll | its own seed |
| captions | 1 or 2 words a card, caps or lowercase, 2-4 lyric words a line, gap width, block position |
| originality | mirror (every other look), a shorter tail with an audio fade, a faint coloured-noise bed + a fraction-of-a-dB level trim |

The structure never varies, captions stay white or off-white (no stickers, no coloured captions as variation
tools), and `original` stays byte-identical to the master. Night clips re-apply the look's grade after NEON so
one video reads as one look. Look names (`gold-anton`, `pink-guy`...) are just labels.

```bash
for L in warm-tall cool-wide bleach-two; do
  python3 skills/artist-breakup-engine/song_edit.py --job <job-id> --song <song-id> --broll work/breakup/broll --look $L
done
```

## Post (only when the creator says so)

1. Upload each video: MCP `upload_media_from_url`, or `POST https://api.creatoros.ca/v1/media?filename=edit.mp4` with
   `CREATOROS_API_KEY` and the raw file as the body. It returns a media `url`.
2. MCP `create_post` / `POST /v1/posts` with the caption, `post_type: "short_video"`, the media url and, for a
   lip-synced video, each target as `{"platform", "account_id", "options": {"isAiGenerated": true}}` so the AI
   label is set (`engine/distribute.py` does exactly this and refuses without an approved manifest).
3. Several accounts: spread the posts over a few hours with jitter (`schedule_at`), not a train of posts minutes
   apart, and rotate which account goes first day to day.

## Examples

Example 1: one video
User says: "Make a breakup edit for my song with the 'remember who you are' line"
Actions: check consent (`PYTHONPATH=skills/artist-breakup-engine python3 -m engine.consent --artist <id>`), `generate_clip.py --artist <id> --quote 12
--base-clip ...`, then `song_edit.py --job <job> --song <song-id> --broll work/breakup/broll`.
Result: `work/breakup/out/<job>/edit.mp4` + `caption.txt`.

Example 2: three accounts
User says: "Give me versions for my three pages"
Actions: render `--look warm-tall`, `--look cool-wide`, `--look bleach-two` of the same job, then (on approval)
upload and schedule each on its own account, hours apart.

## Troubleshooting

Error: `refused: ... no consent_ref` / `consent is missing scope(s)`
Solution: write the consent record with both scopes and `status: approved`. Never bypass the gate.

Error: `refused: artist has no voice_id`
Solution: run `tools/clone_voice.py` and paste the id into the artist config.

Error: `403 API model creation limit reached` from Fish
Cause: the Fish wallet can't create new voices. `clone_voice.py` falls back to ElevenLabs by itself; set
`"voice_provider": "elevenlabs"` with the new id.

Error: `Set CREATOROS_API_KEY ... Sync needs a public URL`
Solution: export your Creator OS key (or set `ENGINE_UPLOAD_CMD` to your own uploader that prints a URL).

Error: `no base clip holds N s of speaking footage`
Solution: cut longer clips, confirm `actively_speaking` in `clips.json`, or shorten the line.

Error: `Error reinitializing filters` on a variant
Cause: a band taller than the source clip. `render()` clamps it and says so; keep `band_h` at or below 1080.

Symptom: the head is cut off at the top of the band
Solution: use wider footage (head and shoulders with room above); check the first frames before posting.

Symptom: the lyric block shows wrong words or lands early
Solution: fix `<song-id>.words.json` by ear (words, s / e, phrase), and move `song_in` onto the first lyric word.
