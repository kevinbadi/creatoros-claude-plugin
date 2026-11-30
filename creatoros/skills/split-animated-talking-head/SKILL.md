---
name: split-animated-talking-head
description: "Turns your own talking-head clip (webcam, phone selfie or camera recording) into a 1080x1920 split vertical short: fresh custom animations in the top slot, your footage in a tall rounded band across the bottom, kinetic captions on the line between them, real logos and screenshots on every named product, portraits of the famous people behind the niche, reaction GIFs on punchlines, Apple-style counters on every spoken number and a hyper-edit layer on the slot. Use when you hand over footage of yourself talking and want the split animated Reel / TikTok / Short. Not for avatar-narrated shorts (split-animated-short) or 16:9 YouTube edits (longform-animated-talking-head)."
metadata:
  version: "1"
  group: "Editing"
  title: "Split Screen Reel (your footage)"
  beta: "true"
---

# Split Screen Reel (your footage)

## Setup (once)

This skill runs on your own machine with your own agent (Claude Code or any agent that can run a shell). Its
scripts live in the Creator OS editing pack:

1. If `${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}/skills/split-animated-talking-head` doesn't exist, call the Creator OS MCP
   tool `editing_pack` (or `GET https://api.creatoros.ca/v1/skills/editing-pack` with your Creator OS API key). It
   returns a download link and the install command: download the zip and unzip it into that folder.
2. Once per install, from the pack root: `bash setup.sh` (needs ffmpeg, Python 3 and Node 20+; it installs the
   Python requirements and downloads the public models and sound effects the pack doesn't ship).
3. Run every command below from the pack root: `cd "${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}"`.

**What you need:** your talking-head clip (required), optionally a script or a reel URL whose words you want to
recreate, and a free Giphy developer key for reaction GIFs (`export GIPHY_API_KEY=...`, from
developers.giphy.com). Everything else (band prep, transcription, rendering) runs locally. Optional:
`WIKIMEDIA_CONTACT=<your email>` so portrait fetches identify themselves politely to Wikimedia.

In the commands below:

```bash
S=skills/split-animated-talking-head        # this skill, relative to the pack root
P=work/<slug>-animated                       # your project folder (slug from the clip name or topic)
```

The bottom band is **the clip you hand over**, never an AI avatar. The clip's audio is the master timeline.
Animations are authored fresh per script: zero pixels from any reference reel, only its words if you give one.

## Critical

Output and band
- **Final video is 1080x1920. Never 720x1280.** Never scale the talking head below 1056x960. If ffprobe on
  `renders/final.mp4` is not `1080x1920`, delete it and start over (Instagram upscales 720p and it looks like mud).
- Band is **1056x960 at y=936**, all four corners rounded r=60, 12px side margins, ~24px of canvas under it
  (y=960 clips the chin). Never `BAND_H+60`.
- **The talking head never moves**: band composited at a fixed `(12, BAND_Y)`. Punch-ins, shake and flashes go on the
  animation slot only.
- **No black strip above the head, no letterbox in the band.** Check band frames at 3 to 4 timestamps, top AND
  bottom rows.
- **Never mux `audio/narration.wav`** (16 kHz Whisper scratch, it sounds bad). Use `narration.m4a` or `-c:a copy`
  from the original clip. No trending or copyrighted sounds baked in (YouTube Content ID).
- **Your footage ships exactly as shot.** No film grain, noise, denoise, sharpen, re-grade or vignette on the band.
  Light fx are a finish for the generated graphics only.

Layout
- **Pack lock:** `AH=598`, `LAYER_Y=262`, `PACK_DY=38`, `BAND_Y=936`. Animations sit just above the captions, never
  hugging the top.
- **IG safe zone:** Instagram's username / audio overlay covers the top 250 px, so the slot is **1080x598 at
  LAYER_Y=262** (canvas 262..860, ending at the caption line). Everything stays FULL SIZE, just closer to the crop
  line; never scale the layer down to fit. Lay each section out for the 598 slot: header chip row at layer y 0..70,
  ghost words at y≈8, heroes from ~y 80 down to the caption line, hero cards ≤ ~500 tall.
- Assets stay inside **x=36..1044** (`SAFE_X`). Stream centers at most `598 - icon_size/2 - 10` after PACK_DY
  (half-sliced icons are a known fail).
- **Captions sit ON the accent line**: Luckiest Guy caps, white fill (`KEY_COL` on keywords, ~18% bigger), 7px black
  stroke, `anchor="ls"` at `y = BAND_Y - 18` so the stroke bottom rests on the line top, drawn after the band. Never
  over the head, never floating. Caption glow is a tight halo (radius from the word height, alpha at most 40).
- **Type:** overlay text Oswald Bold (`AR`), captions Luckiest Guy (`CAP`), terminals Menlo (`ML`, `index=0`, or
  the system mono on Linux). Never Arial in the slot.
- **Colors:** lifted graphite wash (`CHAR=(48,50,58)`, `slot_vignette(a=22)`). Never near-black (14,15,18), never a
  paper / sage / coral palette.

Premium finish (default on)
- Copy `templates/premium_fx.py` next to render.py.
- **Liquid glass:** header chips = `PF.glass_pill(txt, AR, size, accent)`, titles = `PF.glass_title(...)`, stamps =
  `PF.glass_stamp(...)`, any card = `PF.mark_glass(img)`. Glass blurs and saturates what is really behind it, bends
  the rim, lit top edge, hairline rim, soft shadow. Requires `PF.GLASS.begin(frame, LAYER_Y, AH)` each frame and the
  premium `place()` (`PF.make_place(W, AH, SAFE_X)`).
- **Type:** big words = `PF.pro_text(txt, AR, size, top=lighter, bottom=col, stroke=...)`, rendered at 2x with a
  gradient fill, clean stroke, contact shadow and a lit top edge. Never plain `d.text` for on-screen popups.
- **Motion:** premium `place()` lands on a spring (one soft overshoot, then still), motion softness that clears as it
  lands, eased exits. Still obeys the no-pulse rule.
- **Camera:** `PF.parallax(t)` slow bg drift, `PF.rack_focus(frame, lt)` at each section start, `PF.slot_push(layer,
  lt, sd)` eased push. No punch_zoom wobble, no shake_offset, no hyperframe flash frames in the premium pass; cuts
  get `whip_wipe` + `PF.light_leak()`.
- **Smooth background, no grain:** build the slot plate with `PF.clean_plate(CHAR, W + 160, H + 160)`, never
  `textured_bg()` (its noise dusting reads as grain). Do not call `PF.grain`. `LF.scanlines` and `LF.hud_scan` stay
  off: at any alpha they stripe a flat plate. Atmosphere comes from `neon_grid`, `bloom_orb` and `slot_vignette`.
  If grain is ever wanted it is slot-only: `PF.grain(frame, t, region=(0, LAYER_Y, W, LAYER_Y + AH))`. A bare
  `PF.grain(frame, t)` dusts the band too and is a failed render.

Content and choreography
- **Density floor:** 6 to 10 live elements; at least 3 pieces at all times (a hero/card, a mark or figure, a chip or
  lane), one GIF or figure per section, something always moving. If a beat has only a chip and a ghost word, add a
  figure row, a GIF or a phone / terminal card.
- **Frame 0 is a packed billboard:** one or two giant faces / a huge number / a huge logo. No white flash or
  hyperframe on the hook. Figure circles of 150 to 220px are banned anywhere.
- **The hook MUST carry a real picture** (a GIF, meme, portrait, screenshot or big logo). A chip plus a text card is
  not a hook. Source it BEFORE choreographing and place it at `t0=-0.4, dur=0.01` so the ease-in has finished on
  frame 0. Use `templates/hook_visual.py`: `HV.hook_visual(slug, t, w=330)` resolves `assets/gifs/<slug>/` →
  `assets/memes/<slug>.png` → `assets/figures/` → `assets/shots/` → `assets/logos/` and frames it. `HV.require()`
  after the render loop **hard-fails the render** if the hook drew nothing; call `HV.mark()` if the hook picture came
  from an explode of real logos, a `figure_spotlight` or a full-bleed screen recording.
- **Beat `t0` = the spoken word**, max lead 0.1s. Never preview a product or number before it is said.
- **Named products get real logos / cards, never text pills.** Claude / Claude Code / Opus / Sonnet / Haiku / Fable /
  Anthropic always use the bundled invader + sphinx, never a favicon.
- **Named figures are mandatory** when the niche supports them.
- **Every spoken number gets an Apple counter** with full figures and live commas, never "2B" as the hero. Nothing
  sits on top of a counting counter.
- **Topic logo conveyor on every cut**; one moving stream per y-band at a time. No loose "$" filler icons.
- **Stacking:** max two big pieces (over 400px) live at once; exit the previous big card at most 0.1s before the next
  `t0`. While a lower third is live nothing else is authored below cy≈380. GIF on one side, hero on the other, never
  both centered.
- **No synced pulse:** no bobbing, no yoyo / repeat scale pulses, no pulsing CTA (one slam + one highlight sweep,
  then still). Big pieces never idle-move; small pieces drift ≤3px with their own phase and period (3.2 to 5.6s).
- **Variety; impact for drama only:** rotate entrances (`entrance(k)`), one use per GIF per video, punch / shake /
  light_hit / hyperframe / slam only on each section's ONE dramatic beat. **Punch-ins are rare:** `punch_beats()`, one
  hero word per section, at least 8s apart, at most 6/min, amt 0.045. If a section has two hits inside 4 s, cut one.
- Whip **or** hyperframe on a cut, never both (both reads as a glitch storm).
- **No HTML overlay layer:** everything is drawn in the PIL compositor.
- On-screen text: no em/en dashes, profanity censored on screen (`sh*t`), audio uncensored.

Picture rules (about the slot; the band stays)
- **Payoff hit lands in the pause.** If `words.json` has ≥0.35s of silence before the punchline word, that visual's
  `t0` is the start of the silence, not the word. A hit on the word gets swallowed by the voice.
- **No identical picture for ~7s.** A still card dies at 2.5s. A screen recording or generated animation may hold
  for the whole spoken stretch only while the picture itself is changing (typing, scrolling, a slow push). The same
  frame twice is a failed beat.
- **The named thing is big and centered.** A tiny mark in the corner fails. Negation is a strike through the real
  logo or card, not a pill that says "no".
- **Square footage stays square.** Fit a 1:1 animation inside the slot and let the graphite wash fill the sides.
- **Markup on a recording lands on the spoken word** (highlight, number, arrow). One kinetic word may fill the slot
  and bleed off the edges, once per video.
- **Look at a contact sheet before encode.** A repeated still, a corner icon or a buried hit is a re-render.

Locked numbers and colors (override after exec of `animation_assets_and_beats.py`; copy `fonts.py` + the ttfs into
every project):

```
AH = 598          # animation layer height
LAYER_Y = 262     # composite at (0, 262): layer covers canvas y=262..860 (below IG's top overlay)
PACK_DY = 38      # add to every place()/conveyor/orbit/ticker/ghost cy
CAP_Y = 867       # top of the caption zone; the word itself is baseline at BAND_Y-18, anchor="ls"
BAND_Y = 936      # talking-head band

INK=(10,11,14)  SILVER=(198,204,214)  STEEL=(92,98,108)
GRAPHITE=(36,38,46)  CHAR=(48,50,58)
NEON=(57,255,132)  ORANGE=(255,122,24)  RED=(255,48,64)
CORAL=ORANGE  PAPER=GRAPHITE
AR=Oswald Bold    CAP=Luckiest Guy (captions only)    ML=Menlo (terminals only, index=0)
```

The layer ends ~7px above the captions. **Never** `LAYER_Y=42` + `AH=840` with heroes at cy≈180-280 (the
vacant-middle bug). Never design at 853 and downscale, never render the whole video at 720. Chips and cards:
graphite + accent bar, Oswald. Accent bars orange / neon / red per section. Hero titles **~960px wide**. Your own
B-roll fills ~1000x500, not a small inset.

**What the best edits in this format did:** your own B-roll used three ways (a banner crop as the reveal on the
product name; a live terminal card that starts zoomed on the command, then pulls back and scrolls with the output;
single-line "LIVE FROM THE REPO" crops, left part of the line only so it stays readable). Spoken feature lists
become a ticking checklist card with one bespoke visual per item. GIFs whose burned-in text matches the spoken line
word for word. A meme beat matched to the spoken line followed by a custom motion piece on the next word (a spinning
wireframe `globe_card` on "planet"). Terminals that type the spoken action, a legend card lighting up per component,
stamps only on the punch words, a kinetic headline + lower third + counter. Match that energy on every cut.

## Required input

You **must** provide a talking-head clip: a file path, a file dropped into the chat, or a URL that **is** your
talking head (download it with yt-dlp / curl immediately). Refuse to start until the clip exists on disk. A
*reference* reel URL is optional and only supplies the words, never its pixels. Vertical 9:16 is ideal;
horizontal / webcam is fine, prep cover-crops it.

## Pipeline

1. **Project folder.** `mkdir -p $P/{source,audio,renders,frames,assets}` and copy this skill's `templates/` in
   (including `apple_counter.py`, `light_fx.py`, `premium_fx.py`, `hook_visual.py`, `fonts.py`, `fonts/`):
   `cp -R $S/templates/. $P/ && cp $S/assets/claude-*.png $P/assets/`. Then `cd $P` (the commands below use
   `../../$S` for the scripts).

2. **Prep the talking head** (first: it is the timeline):

```bash
python3 ../../$S/scripts/prep_talking_head.py --clip "/path/to/your/clip.mov" --workdir . --whisper \
  --whisper-prompt "names you say: your brand, products, people"
```

Writes `source/talking_head.mp4` (native resolution, never downscaled), `audio/narration.wav` + `.m4a`,
`renders/talking_band45.mp4` (**1056x960 @ 30fps**, rounded later in compose), `source/meta.json` (`DUR`, crop) and
`audio/words.json`. Transcription uses the pack's shared word-timed transcriber (`lib/words.py`).

Inspect band frames at **3 to 4 timestamps** (the head can drift mid-clip). Keep the **full hat / hairline in
frame** with a sliver of space above (backward caps sit higher than Haar's face box). Default `--head-pad` is 0.35.
If the crown is clipped, lower `--crop-top` (and raise `--crop-h` to keep the 1056:960 aspect), but never below the
clip's own black region: prep scans the whole clip for the first lit row and clamps the crop under it
(`content_top`), and refuses a band with black top rows (`verify_band_top`). A black strip above the head is a
failed prep, not a look. If the chin clips after that, the band position is the first lever, not a tighter crop.
Prep transcodes the band to 30fps so cv2 reads 1:1 with render frames (phone clips are often 24 / 60fps). Fix
mishears in `words.json` now (product names, and play the first 2 s: Whisper also drops or swaps the opening word).

3. **Get the script (words to animate).**
   - Default: the transcript (`audio/words.json`) **is** the script.
   - Extra script given: use it, but **time** beats to the clip's word stamps, not to the written pacing.
   - Extra URL given (IG / YT / TikTok to recreate): transcribe that source for its words only (yt-dlp; Instagram
     may need a login, so ask for a TikTok / YouTube copy or a downloaded file). Fix product names against its
     caption. Your clip still owns picture and audio.

4. **Guard on-screen text.** Em/en dashes are banned from overlays. Censor spoken profanity on screen (`sh*t`),
   leave the audio uncensored. If a recreated script names another creator, strip or swap those names in overlay
   copy.

5. **Source real brand art** (before choreography). Walk the transcript for every named product, tool, model or
   company. For each, fetch a real mark into `assets/logos/<slug>.png` and a social / product card into
   `assets/shots/<slug>.png` when it exists:

```bash
python3 ../../$S/scripts/fetch_brand_asset.py --name notion
python3 ../../$S/scripts/fetch_brand_asset.py --name gitnexus --github abhigyanpatwari/GitNexus
python3 ../../$S/scripts/fetch_brand_asset.py --name claude    # copies the bundled invader + sphinx, never a favicon
```

   Claude family: `templates/claude_marks.py`.
   - **Invader** (`place_claude_invader`): block Space-Invader with idle dance + walk cycle. `look_at=(x,y)` in layer
     pixels slides the pupils toward that point (blinks on its own). `grab="right"|"left"|"both"`, `grab_at=(x,y)`,
     `grab_t=0..1` (0 rest, ~0.55 reached, 1 holding / lifted); `hold=` an RGBA (e.g. `skill_chip("SKILL.md")`)
     sticks a card to the hand once `grab_t > 0.55`. `morph=0..1` = starburst scatter.
   - **Sphinx** (`place_claude_sphinx`): the starburst badge, spinning mark for Opus / Sonnet / Haiku / Anthropic and a
     secondary badge next to the invader.
   - `place_claude(layer, cx, cy, lt, word="claude", look_at=..., grab="right", grab_at=..., grab_t=...)`.

   Every other named product: official SVG / PNG (Wikimedia / simple-icons / site favicon) → GitHub avatar +
   OpenGraph card → Google s2 favicon. Convert SVG with `qlmanage -t` on macOS (or `rsvg-convert` / `cairosvg`
   elsewhere). **A named product appears as a logo, icon, screenshot or orbiting mark, never a text-only pill if a
   mark can be fetched.** Punch near-white backgrounds to alpha; keep dark full-bleed logos as round badges. If
   nothing is found, pass `--github owner/repo` or source the mark by hand.

5b. **Source the faces.** Whenever the transcript names a company, model or niche with famous people behind it, put
   those people on screen. Niche map: `fetch_figure.py --list` (claude / anthropic, spacex, openai, marketing,
   business, sales, google, nvidia, meta, ...).

```bash
python3 ../../$S/scripts/fetch_figure.py --niche claude --top 4
python3 ../../$S/scripts/fetch_figure.py --name "Jensen Huang" --wiki Jensen_Huang --x nvidia --role "NVIDIA CEO"
# -> assets/figures/<slug>.png (800x800 face-cropped) + <slug>.json {name, role, credit}
```

   - **Always view the fetched portraits** (contact sheet) before choreographing; swap with `--name/--x --force` if a
     crop is a stranger or a decade old. Eyeball any Wikidata `warn` line (name matches can return the wrong person).
   - Helpers in `templates/media_marks.py`: `figure_row` (lineup), `figure_spotlight` (one person is the beat),
     `figure_card` / `figure_round`. **Face lands on the spoken word** (`word_onset(words, "anthropic")`). Pair with
     the brand mark.
   - **Size lock:** hook 1 face = `figure_spotlight(size=560)` or `figure_round` 520 to 620; 2 faces =
     `figure_row(size=480, gap=12)`; never 3+ tiny heads on the first section. Body: single circle ≥280, 2 to 3-up
     row ≥320, spotlight ≥480. Banned: 150 / 170 / 190 anywhere. Max one lineup per section.

5c. **Pull reaction GIFs** (needs `GIPHY_API_KEY`). Punchlines, flexes and shocks get a real reaction GIF, not a
   text pill.

```bash
python3 ../../$S/scripts/fetch_giphy.py --query "mind blown" --list          # look first
python3 ../../$S/scripts/fetch_giphy.py --query "mind blown" --slug mind-blown --pick 1
python3 ../../$S/scripts/fetch_giphy.py --id 75ZaxapnyMp2w --slug mind-blown  # a specific id
# -> assets/gifs/<slug>/f0001.png ... @30fps (≤4s, 720px wide) + meta.json
```

   `references/gif-ledger.json` (created on first use) remembers every GIF you used so each edit gets fresh ones;
   `--allow-reuse` overrides, `--jpg` stores frames as JPG (about 1/6 the disk). **The hook's GIF / meme comes first**
   (it is the scroll-stop). A meme or screenshot you drop in `assets/memes/<slug>.png` works the same through
   `hook_visual()`. **Eyeball frame 1** (drop slurs / burned-in subtitles, the wrong person, a joke that misses the
   line). One GIF per beat, 5 to 8 per video, never the hero over 2.5s, never covering a 960px title. Later-section
   stack: title at cy≈125, a pair of ~400px GIFs at cy≈450. GIF audio never mixed in. Rating pg-13. Pick short ones
   from `--list` (a 12s loop is 360 PNGs).

5d. **Topic logo conveyor (staple).** Every video gets a full-width horizontal scroll of 5 to 8 icons tied to THIS
   edit (110 to 140px, graphite badges), drawn through `guarded_conveyor`. On the hook also place 1 to 2 **giant**
   logos (360 to 520px).

```python
from media_marks import topic_marks
marks = topic_marks(["openai", "cursor", "docker", "cloudflare", "vapi"], size=120)
guarded_conveyor(layer, 400 + PACK_DY, max(0, lt - t0), marks,
                 conveyor_marks, name="topic-lane", speed=180, gap=22)
```

   One moving stream at a time; it owns its y-band; `lanes.reset()` every frame. Marks must match the video (eyeball
   each PNG). Never on the caption line; center at most `598 - size/2 - 10` after PACK_DY. Gate the lane off before a
   lower third slides in (`if lt < t_named - 0.05 or lt >= t_after:`). Full steps 5b to 5d:
   `references/faces-gifs-conveyor.md`.

6. **Author the animation** (fresh per script): split the narration into sections at spoken anchors using
   `audio/words.json` + `source/meta.json` `DUR` (set `DUR` from meta, not the template's value). Read the whole
   transcript for niche and vibe first, and plan portraits / GIFs wherever the topic supports them. Target **6 to 10
   elements on screen at once**. Prefer **motion graphics over copy**: spinning logos, GitHub / product chrome
   (`shot_card`), terminals with ticking lines, skill-file grids, computer mockups, scan HUDs, force-directed graphs,
   brand badges, code rain, locks / skulls / bombs when the topic is hacks. Text cards caption a graphic, they are
   not the graphic. **Do not default every beat to `orbit_marks`**: rotate zigzag, explode, ticker, cascade,
   loop-arrows, Ken Burns. One orbit per video is plenty. Scene content must MATCH what is being said.

   **Cold open:** frame 0 must already be packed (scroll-stop shows the first frame). Atmosphere uses `place(...,
   t0=-0.4, dur=0.01)`. **Never** start the first beat at `t0=0` with `dur=0.3` (blank frame 0). No white flash on
   the hook section.

   **Beat `t0` is the spoken word, not the section start:** `t0 = word_start - section_start`, max lead **0.1s**.
   Never put "300" / "2B" / a named product on screen while you are still winding up to say it. Do not preview later
   named products in an earlier section. Generic cold-open atmosphere (computer, skills, "installing") is the
   exception.

6b. **Every spoken number gets a counter.** Money, stars, downloads, views, followers, counts, years, percentages,
   "10 p.m.", "3 times a day": a count-up lands on it.

```bash
python3 ../../$S/scripts/number_beats.py     # reads audio/words.json
#  26.40s   100  socials  <- "100 socials"
#  48.46s  $20/mo         <- "20 bucks a month"
```

   `number_beats(words)` (in `hyper_edits.py`) understands digits, spelled numbers, scales ("2 billion", "9.3k"),
   money, "%", "3 times", "10 p.m.", "per month" and a trailing label word; it skips bare version digits ("Gemma 4").
   Fix mishears in `words` first so the detector sees the real number.

   Every hero number renders through `templates/apple_counter.py` (`counter_card` and `odometer_card` in media_marks
   delegate to it): SF Pro Display Bold rolling digits on a frosted glass card (Oswald fallback off macOS), odometer
   carry, no leading zeros, full figures with live commas (`2,000,000,000` not `2B`), in-out easing for 10k and up,
   bare 1900 to 2099 treated as a year unless `"style": "count"` or a label is passed. Park at 0 up to ~0.2s before
   the number word, count on it, land on the unit word. The counter is the only big piece while it counts. Sizes:
   hero 10k and up `w=1000, h=400`; smaller `w=440-560, h=300-320`. Hero counts are authored by hand (example in
   `references/apple-counter.md`); `auto_counters(layer, BEATS, t, a, place, handled=HANDLED)` once per frame covers
   what the choreography misses.

7. **Pacing (locked):** nothing on screen >2.5s *as the hero*; supporting orbiting marks / code rain / ghost words
   stay through the beat. 0.3s directional entrances with ±8° tilt + overshoot pop; exits fly up before the next
   beat; per-section Ken Burns; white flash cut at section starts **except the first**; ghost words parallax-drift;
   something always moving. Rotate entrances (slam, whip, drop-bounce, tilt-in, typewriter) so no two consecutive
   beats use the same move. If >0.4s would only show a ghost word, add another graphic.

7b. **Hyper-edit layer** (`templates/hyper_edits.py`), animation slot only, deterministic in `t`:
   - Punch + shake per frame: `layer = punch_zoom(layer, punch_scale(t, PUNCH_T, amt=0.045))`, `sx, sy =
     shake_offset(t, HIT_T, amp=14)`, `frame.alpha_composite(layer, (sx, LAYER_Y + sy))`. `PUNCH_T =
     punch_beats(words, PUNCH_WORDS)`; never `keyword_onsets` for punches (KEYWORDS only colour captions).
   - Hyperframes: 1 to 2 frame accent inserts on cuts (`hyperframe(frame, t, CUT_T, FPS, region=(0, LAYER_Y, W,
     AH))`). Never on the hook, never on a counting odometer.
   - Whip cuts between sections (`whip_wipe(..., lt / 0.16, direction=whip_dir(name))`), whip OR hyperframe per cut.
   - Shake on section cuts plus at most 3 to 5 biggest claims, at most 0.26s.
   - Spring entrances (`spring_preset`, `ease_back_out`, `slam_in`), rotated via `entrance(k)`.
   - Freeze hit (`freeze_hit`) max one per video. Text fx: `count_up`, `typewriter`, `highlight_sweep`,
     `caption_impact`.
   Target: a 60s video feels like ~40 cuts though the band is one take. Full parameters:
   `references/hyper-edit-and-light-fx.md`.

7c. **Light fx** (`templates/light_fx.py`), slot only: `neon_grid`, `bloom_orb` behind the invader / hero,
   `slot_vignette` from frame 0; `light_hit` on the section's dramatic beat; `light_rays` only for the CTA / one hero
   flex; `caption_bloom` drawn before the word as a tight halo.

8. **Compose** (`templates/split_55_45_compositor.py`, adapted in the project; it is an example from an earlier
   edit, rewrite its per-section choreography):
   - Canvas **1080x1920**, coordinates in 1080-space (center **x=540**). The template's older example writes
     720-era numbers wrapped in `s()` (x1.5); new choreography uses 1080 numbers directly, never double-wrapped.
   - Animation layer **1080x598**, composited **1:1** at `(0, 262)`. Apply **PACK_DY = 38** inside `place()` (and
     conveyor / orbit / explode / zigzag / ticker / waveform / ghost y). After the offset heroes land around canvas
     y≈500-660; footer chips kiss y≈850. Cards ~960-990 wide, hero numbers ~960x400-520, intro logos 360-520px, body
     logos 280-360px, conveyor marks 110-140. Author `place(..., cy)` in the old 200-400 hero range and let PACK_DY
     drop them. Side-column pieces: `cx ≥ 270` for ~450px cards, `cx ≥ 180` for ~180px icons; prefer `frm="up"` /
     `"down"` for left-column assets. Do not shrink with `R(..., 0.78)`.
   - Band **1056x960 at y=936**, r=60 all corners, from `renders/talking_band45.mp4` (hard-fail if missing or under
     ~1s). Hold the last frame if the clip runs short of `DUR`.
   - Captions as in Critical: one word, pop on word onset, KEYWORDS in `KEY_COL`, windows disjoint using the word
     times.
   - Cache card renders by state (a `CACHE` dict): ~1,900 frames in ~5 min.
   - Parallel `RANGE=a:b` chunks: before the loop, `band_cap.set(cv2.CAP_PROP_POS_FRAMES, todo[0])`, or the head
     renders from 0:00 in every chunk.

9. **Encode:**

```bash
ffmpeg -y -framerate 30 -i frames/out/f%05d.jpg -i "/path/to/your/clip.mov" \
  -map 0:v:0 -map 1:a:0 -c:v libx264 -pix_fmt yuv420p -crf 16 -c:a copy \
  -movflags +faststart -shortest renders/final.mp4
ffprobe -v error -select_streams v:0 -show_entries stream=width,height -of csv=p=0:s=x renders/final.mp4
# must print 1080x1920
ffprobe -v error -select_streams a:0 -show_entries stream=sample_rate,channels -of csv=p=0 renders/final.mp4
# must print the source's rate (e.g. 44100,2 or 48000,2); 16000,1 means the Whisper scratch got muxed
```

   (`-i audio/narration.m4a -c:a aac -b:a 192k` also works when the original clip's audio codec can't be copied.)
   Review a tiled overview + 2 to 3 full-res frames for collisions / crop. Verify the band is untouched: measure
   high-frequency noise on a flat patch of the head in the final and the source at the same frame; they must match.
   Deliver `work/<slug>-animated/renders/final.mp4`.

10. **Sound (optional):** the `sound-design` skill puts an effect on every on-screen action and levels to -14 LUFS.

11. **Post (only when you say so):** upload with the Creator OS MCP `upload_media_from_url` (or `create_upload_link`, or
   `POST https://api.creatoros.ca/v1/media`), then publish or schedule with MCP `create_post` / `POST /v1/posts`
   (post type `short_video`).

## Devices v2 (raised split + device library)

`templates/kev_devices.py` (`import kev_devices as KD`) and `templates/niche_broll.py` (`import niche_broll as NB`)
are an additive device library: nothing older imports them, so they never change an existing render. Self-contained
(PIL + numpy + ffmpeg); fonts Oswald, Luckiest Guy, Inter; Claude UI mark `templates/assets/logos/claude-starburst.png`.
`scripts/demo_devices_v2.py` renders a preview frame of every device (placeholders unless you pass `--broll` /
`--hosts` with your own clips) into `work/devices_v2/` plus a contact sheet: look at it to pick devices.

### Layout: the middle-800 px face rule

A scroller sees the middle ~800 px of a 1920 frame first, so **your face sits inside it**:
- `KD.SPLIT_V2 = 900`: panels are designed at **1080 x 1056** (`KD.PW, KD.PH`) and `KD.slot_scale(panel)` scales
  them into a **920 x 900** slot centred over a blurred (r 28), dimmed (alpha 110) copy of the same panel. The band is
  then **1080 x 1020** from y 900.
- Crop the band so your **eyes land at y ~1260 to 1300** (`KD.EYE_LINE_V2`). On a 1920x1080 source the band crop is
  `w x (w*1020/1080)` at a fixed (x, y) set once per take (store it as `source/face_crop.json`). Head never touches
  the split line, chin never cut.
- `KD.SPLIT_LEGACY = 1056` (panel unscaled, 864 band) is still valid; prefer 900 for talking heads.
- Captions sit centred ON the split line (`KD.draw_caption(frame, t, groups, SPLIT, acc)`, Luckiest Guy 66, 8 px ink
  stroke, live word in the accent); keep panel content above **`KD.CAPTION_SAFE = 980`**. `KD.split_frame(panel,
  band, t, groups)` does panel + band + 6 px accent line + caption in one call.
- This layout replaces the 598 slot / 1056x960 band only when chosen for the whole edit; never mix the two.

### Camera rule

- **Arrive-at-key push-ins on the panel only.** `cam = KD.cam_keys(t, [(t_word - 0.1, cx, cy, zoom), ...])` holds on
  a key, then eases into the next over the last 0.45 s, so the camera arrives ON the spoken word. `panel =
  KD.apply_cam(panel, *cam)` before `slot_scale`. Zoom 1.4 to 1.5 on a number / badge, back to 1.0 on the next beat.
  `KD.offer_panel(..., cam=[(t, "countdown"), (t, "price") ...])` has named focus points (`KD.OFFER_FOCUS`).
- Each scene cut gets `KD.cut_settle(panel, t, cut_t)` (1.06 to 1.0 over 0.18 s).
- **The face band never moves, is never zoomed, filtered or graded.**

### When to use each device (trigger = the spoken line; `t0` = that word, max lead 0.1 s)

| Device | Fires on | Notes |
|---|---|---|
| `claude_home(t, typed, menu=..., tool_chip=..., greeting=...)` | "type", "slash ...", "just ask Claude", any command you say | Type with `KD.typed_at(t, t_word, t_end, "/cmd args")`; the slash menu row shows while typing; pop a "TYPE THIS IN CLAUDE" pill when it completes. Pass your own `greeting` ("Evening, Sam"). |
| `connectors_page(t, k, name, url)` | "go to connectors", "add custom connector", "paste the URL", "click connect", "sign in" | k = {open, custom, name, paste, click, sign}. Cursor travels and clicks, modal types Name + URL, Connect turns green, STEP 1/2/3 pill follows. Use the real MCP URL. |
| `prompt_skill(t, k, prompt, skill_file)` | "connect the MCP", "attach the skill", "one prompt" | .skill chip lands on "attach", prompt types on "type", STEP pills. |
| `gen_grid(t, t0, clips, labels, prompt, callouts=...)` | "generate", "8 videos at once", a batch of jobs | 8 shimmer tiles with %, each flashes white and turns into its playing clip. Real generated clips only. |
| `clip_grid_reveal(t, t0, clips, banner)` | the results being shown ("here are all 8") | Full-panel 4 x 2 clip wall in a 0.07 s stagger. |
| `ig_logo(size)` | any "Instagram" | Drawn glyph, no fetch. |
| `ig_accounts(t, t0, accounts)` | "8 Instagram accounts", "each page has its own host" | 2 x 4 account cards with live circular avatars. |
| `schedule_board(t, t0, rows, hl_keys)` | "what to post / when / who to engage with" | Column highlight follows the words: hl_keys = [(t_what, "WHAT"), (t_when, "WHEN"), (t_who, "WHO")]. |
| `scale_it(t, t_find, t_scale, hero, smalls)` | "find your best performing reel" then "scale it" | Views counter climbs, hero slides left, 6 copies multiply, SCALE IT stamp. |
| `bar_chart(t, title, bars, source=...)` | a market / stat comparison ("$250B to $480B") | Bars grow from their own words with live values; always show the source pill; one tilted stamp on the punch word. |
| `offer_card` / `offer_panel(t, t0, plan, cam=...)` | the offer, price, discount, countdown | Numbers must be live from the sponsor on render day; countdown ticks from the real remaining time. |
| `free_offer(t, k, logos)` | "completely free", "3-day free trial", "up to 70% off" | FREE slam, trial pill, offer card. |
| `comment_cta(t, t0, keyword, ribbon=...)` | "comment KEYWORD" | White COMMENT bubble, keyword in Luckiest Guy. The keyword comes from the transcript, 1 to 2 syllables, never a name. |
| `showcase(t, t0, title, prompt, clip_frame, chips=...)` | the money shot: what one model / tool makes | **Full frame**, replaces the whole 1080x1920 for its span (band hidden): big name, prompt types, result letterboxed on black, spec chips on the spoken words, credit pill, captions at `KD.SHOWCASE_CAPTION_Y`. |
| `header_accent(text, accent)` + `callout(cv, t, t0, text, tx, ty, ax, ay)` | a section header / pointing at a detail on a real screen | Big white header with ONE accent word; white text with a hand-drawn arrow. |
| `cursor(cv, t, path)` | any click on a rebuilt or real screen | Arc glide, ripple on click, returns the reached index. |
| `browser(shot, url)` | a real website / product page | Chrome window holding a real screenshot, `scroll=` px. |
| `iso_monitor(t, inner)` / `phone(t, inner)` / `md_file` + `fly` | "my computer", "on your phone", a file moving between tools | 3D-turned monitor and handset with live content; a SKILL.md card flying on an eased arc. |
| `mascot(cv, cx, by, s, t, name, label=)` | your agents / tools as characters | Recoloured pixel invader, idle breathing only. |
| `NB.NicheBroll(paths, tag=...)` / `shorts_strip(t, clips)` | "fitness creators", "real estate agents", any niche you name | Real shorts of that niche, see B-roll below. |

Accent: `acc=KD.CLAUDE` (orange) by default; `KD.LIME` only when a sponsor's brand is lime. Pass the accent into
every device and the caption; one accent per video.

### Showcase vs price race (read the sponsor brief first)

- **Showcase** (`KD.showcase`) = one model / tool, its own result, its own specs. Safe for any sponsor.
- **Price race** = the same clip twice with racing price counters: use the `price-race-split` skill
  (`skills/price-race-split/scripts/price_race.py`, import `frame(t, clip_frame, cfg)`).
- Many brands ban comparisons with other models. Any sponsor brief with a competitor rule gets the showcase;
  comparisons only on your own unsponsored edits.

### B-roll: real footage only

1. `python3 ../../$S/scripts/fetch_niche_shorts.py <tag> --n 6 --out assets/broll/<tag>` lists
   `https://www.youtube.com/hashtag/<tag>/shorts`, downloads, trims a window (no audio) and writes a contact sheet per
   clip + `_contact_sheet.jpg` + `manifest.json`. `--list-only` to preview. 403 = `yt-dlp -U`.
2. **LOOK at every contact sheet.** Set `"approved": false` in the manifest for burned-in subtitles / watermarks,
   another creator's face as the hero, or anything off-niche. `NB.manifest_clips()` skips unapproved clips.
3. `reel = NB.NicheBroll(NB.manifest_clips(dir), tag="#fitness", acc=KD.CLAUDE)`; `panel = reel.frame(t -
   t_section)`: the 9:16 short as a rounded card over a blurred fill, one eased swipe every 3 s (`every=`,
   `swipe=0.4`). Footage ships as shot.
4. Never AI-generated stand-ins for niche B-roll, never placeholder gradients (`KD.placeholder_clip` is for previews
   only). Other creators' clips are reference B-roll: keep them short and credit / clear them for anything you post.

House rules still apply: every device runs text through `KD.clean()` (no em/en dashes), no grain, scanlines or
noise, springs that land once (`KD.pop_in`), beat `t0` = the spoken word, contact-sheet before encode.

## Other proven patterns

- **Partial edit / source passthrough:** when only the first N seconds need animating (the rest already carries its
  own B-roll), set `CUT_AT`, animate only the sections before it, and from `CUT_AT` write the source frame verbatim
  plus `draw_caption()` at the same `CAP_Y`, with one `hyperframe` on the cut. Check the source's own split line
  first (a brightness-jump scan) so captions do not land on its B-roll.
- **Live product B-roll inside a browser-chrome card** in the slot: map absolute time windows to source time, seek
  per frame, keep the window under a name tag + scoreboard chip.
- Demo: `python3 $S/scripts/demo_claude_dance.py` renders the invader dance to `work/claude-dance-demo/`.

## Examples

**Example 1: standard split edit from your clip**
You say: "Here's my talking head clip, make the split animated version."
1. `mkdir -p work/gitnexus-animated/...`, copy `templates/`, `cd` there.
2. `prep_talking_head.py --clip <clip> --workdir . --whisper`; check band frames at 3 to 4 timestamps; fix
   product-name mishears in `audio/words.json`.
3. Fetch marks, faces, GIFs (`--list` then `--pick`), run `number_beats.py`.
4. Author sections, compose at 1080x1920, encode with the clip's real audio, ffprobe for `1080x1920` and the source
   sample rate.
Result: `work/gitnexus-animated/renders/final.mp4`, band 1056x960 at y=936, captions on the accent line. Posted
only when you say so.

**Example 2: your clip plus a reel to recreate**
You say: "Use my selfie clip but recreate the visuals from this reel."
1. Prep your clip first (it owns picture and audio).
2. Get the reel's words only; never its pixels.
3. Author beats timed to your clip's word stamps.

**Example 3: wrong skill**
You say: "Make a split animated short with my HeyGen avatar narrating this script."
Load `split-animated-short` instead.

## Troubleshooting

**Error:** `band has a black strip at the top at t=[...]s` (prep)
Cause: the crop starts above the recorder's black region, which can move mid-clip.
Solution: RAISE `--crop-top` (or rerun prep, which clamps under `content_top`). Never lower it.

**Symptom:** black rows at the BOTTOM of the band
Cause: letterboxed source (the picture is a ~608px strip inside a 1080x1920 frame).
Solution: measure the lit rows and rerun prep without `--whisper` (keeps your fixed words.json) with a cover crop at
1056:960, e.g. `--crop-top 656 --crop-h 608 --crop-x <face_cx-334> --crop-w 669`. Upscale is fine; letterbox is
not.

**Error:** `refusing a downscaled source` / `band is WxH, refusing anything below 1056x960`
Solution: use the original clip at native resolution; never ship 720p.

**Symptom:** hat / crown clipped, or the face crop missed (side-on, backlit, hatted head)
Solution: adjust `--crop-top` / `--crop-h` (keep 1056:960) or raise `--head-pad`.

**Symptom:** audio sounds bad
Cause: `audio/narration.wav` was muxed. Solution: mux the original clip audio with `-c:a copy`.

**Symptom:** talking head out of sync in parallel `RANGE=` chunks
Solution: `band_cap.set(cv2.CAP_PROP_POS_FRAMES, todo[0])` before the loop.

**Symptom:** wrong words in captions ("Clod", "slot" for "slop", "GBT")
Solution: pass `--whisper-prompt` with the names you say, play the first 2 s, fix `words.json` before
`number_beats` and captions.

**Symptom:** half-sliced icons along the bottom of the slot
Solution: keep stream centers at most `598 - icon_size/2 - 10` after PACK_DY (conveyor / orbit helpers don't clamp).

**Symptom:** lower third collides with the topic lane
Solution: gate the lane with the lower-third window so it exits first.

**Error:** `GIPHY_API_KEY not set`
Solution: `export GIPHY_API_KEY=<your key>` (free at developers.giphy.com).

**Error:** `could not fetch a mark for <name>`
Solution: pass `--github owner/repo` or source the mark by hand; never fall back to a text pill when a mark exists.
