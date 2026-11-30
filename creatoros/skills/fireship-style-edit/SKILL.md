---
name: fireship-style-edit
description: "Builds a faceless, fast tech-news video in the Fireship 'Code Report' style (16:9, 1920x1080): the narrator is never on screen, every line is shown literally with B-roll (real footage of the person or event, real doc screenshots with an orange highlighter sweep, tweet cards with platform mark and profile pictures, headline card stacks, cutouts, memes, slapped-on sticker text, built-up systems diagrams, glitch cuts), a hard cut every ~2 s over a continuous music bed at ~210 wpm deadpan narration. Use for a news roundup, an 'everything you missed' video, a faceless tech explainer or any voiceover-driven B-roll edit. For a vertical short use fireship-style-short."
metadata:
  version: "1"
  group: "Editing"
  title: "Faceless News Video"
  beta: "true"
---

# Faceless News Video (Fireship-style "Code Report" format)

## Setup (once)

This skill runs on your own machine with your own agent (Claude Code or any agent that can run a shell). Its
scripts live in the Creator OS editing pack:

1. If `${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}/skills/fireship-style-edit` doesn't exist, call the Creator OS MCP
   tool `editing_pack` (or `GET https://mcp.creatoros.ca/v1/skills/editing-pack` with your Creator OS API key). It
   returns a download link and the install command: download the zip and unzip it into that folder.
2. Once per install, from the pack root: `bash setup.sh` (needs ffmpeg, Python 3 and Node 20+; it installs the
   Python requirements and downloads the public models and sound effects the pack doesn't ship).
3. Run every command below from the pack root: `cd "${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}"`.

## What you need

- **Your voiceover** (you record it, or text to speech on your own ElevenLabs account, key `ELEVENLABS_API_KEY`).
- **yt-dlp** (`pip install yt-dlp`) for event footage.
- **A Giphy API key** for meme cut-ins: `export GIPHY_API_KEY=...` (free at developers.giphy.com).
- **A music bed you own or that is royalty-free** (it runs the whole video).
- Optional: `WIKIMEDIA_CONTACT=<your email>` for the portrait fetcher's user agent.

The grammar here was learned by measuring a Fireship upload (5:40, 1080p, 23.976 fps): cuts, element changes,
narration speed, loudness. **Learn the grammar; never copy their assets.** No Fireship footage, music, logo or the
name "Code Report". Your show title is your own (`SHOW_TITLE`, e.g. "The Daily Report").

Files in this skill:
- Engine: `skills/fireship-style-edit/templates/fireship_engine.py`. Template + device demo: `templates/render_template.py`.
- Real event footage: `skills/fireship-style-edit/scripts/fetch_footage.py` (yt-dlp search, download, 1 s contact sheet, accurate cut).
- Real docs: `wikipedia_extract()` + `wiki_doc()` in the engine (REST API, no browser).
- `scripts/capture_page.mjs` screenshots a page with the highlighter applied in the page. It needs Playwright
  (`npm i playwright`): optional, never the default. Prefer fetching the text and drawing a `doc_card`.
- Helpers shared with the talking-head skills: `skills/split-animated-talking-head/scripts/fetch_giphy.py` (memes),
  `fetch_figure.py` (real portraits of public figures), `fetch_brand_asset.py` (real logos).

## 0. Critical rules: LITERAL VISUALS

The picture shows **exactly what the sentence says**, as literally as footage allows. If the intro says the Prime
Minister of Australia spoke, the shot is the Prime Minister speaking, not a flag.

- **A person did something**: footage of THAT person doing it (the PM at the UN podium speaking, a CEO on stage
  holding the chip). Find it with `fetch_footage.py --search "<person> <event>"`. A flag, a city skyline or a logo is
  NOT a substitute for the person; it is at most an overlay.
- **A company did something**: its product/event footage or its own page, plus the logo as an overlay.
- **People reacted**: tweet cards (with platform mark + profile pictures, see below) or reaction memes.
- **An abstract mechanism**: the built-up diagram.
- A shot that is only a logo/sticker on black is the **last resort**, at most 1 in 8 shots.
- Write the shot list as `time | exact VO words | what is literally on screen | source` and reject any row where the
  screen doesn't depict the words.

**Tweet cards always look real.** `tweet_card()` draws the X mark top-right, a profile picture and the
reply/repost/like/views row. Profile pictures: a real public figure gets their real photo
(`skills/split-animated-talking-head/scripts/fetch_figure.py` then `avatar="assets/figures/<slug>.png"`); a made-up
handle gets `avatar=None` for the generated gradient-initials avatar. Never put a random real stranger's face on an
invented post, and never invent words for a real person: a card with a real person's name/photo must show a post they
actually made (fetch the text, keep it verbatim). Jokes go on made-up handles.

**Clip rule:** no single third-party clip on screen for more than 10 s in a row; cut away and come back if needed.
Whether you may use a clip at all is your call and your responsibility (news commentary is usually the safest ground).

### Memes and captions
- **Fresh GIFs every video.** Don't fall back on the same reaction set (shocked, mindblown, detective, money...).
  `fetch_giphy.py` keeps a ledger of every GIF id you've used and refuses repeats (`--allow-reuse` to override).
  Store frames with `--jpg` (about 1/6 the disk).
- **The meme is literal to the line, and niche when possible.** Pull the concrete noun/verb out of the sentence and
  search for it: "a new wave of models" -> an actual wave; "don't even speak" -> a "shh"; "saves tokens" ->
  coins/jackpot; "banned" -> BANNED. Prefer tech memes where they fit. A shot that only shows a badge or sticker on
  black while the line names something visual is a miss.
- **Look at every GIF on a contact sheet before using it**; reject off-topic, blank, political or <0.5 s results and
  re-query (plan on re-fetching about a third of them).
- **Never show the same word twice on screen.** `dead_frame_captions(WORDS, shots=shots)`: captions only fill frames
  whose shot has no background and no active layer. Cards that build (three panels, pillar lists) draw every row
  dimmed from the first frame so the frame is never empty and never needs a caption.
- Batch fetch loops: give each `fetch_giphy.py` call `</dev/null` (ffmpeg inside it eats the loop's stdin otherwise).

### Don'ts (hard bans)
- No face cam, no captions track, no bottom progress bar.
- No static frame > 1.5 s, no shot > 3 s unless something is building.
- No empty frame while the VO is speaking (`dead_frame_captions`), no punch-in that crops a card or sticker.
- No generic stock "AI brain" imagery: every visual is the actual thing being discussed.
- No stand-ins for a named person (flag, skyline, logo) when footage of the person exists.
- No tweet card without the platform mark and a profile picture.
- No Fireship assets, music, logo, fonts-as-branding or the "Code Report" name.
- No em or en dashes in on-screen sticker text.

## 1. The numbers (measured, hit these)

| Metric | Reference | Rule |
|---|---|---|
| Hard cuts | 107 in 340 s | a new shot every **~2.2 s median** (mean 3.2) |
| Element changes | new sticker / card / arrow every ~1 to 1.5 s inside shots | **nothing static > 1.5 s** |
| Longest shots | 31 s diagram build, 17 s doc highlight, 14 s phone-mock story | long shots only if they **build** (diagram grows, highlighter reads along, cards stack) |
| Narration | 1,207 words / 340 s = **213 wpm**, only 19 pauses > 0.35 s | jump-cut every breath out; VO is continuous |
| Narrator on screen | **never** | faceless, always |
| Burned-in captions | **none** | no subtitle track (text appears only as stickers/cards) |
| Audio | continuous music bed ~2 to 3 dB under VO in gaps; loudness range **3.2 LU** | ducked bed + compressed VO, `mux()` normalises to -14 LUFS |
| Aspect / fps | 16:9, 23.976 | 1920x1080, 30 fps |

## 2. Script formula (with timings from the study)

1. **Cold open, 0 to 65 s (~19%)**: first line is a deadpan absurd personal joke ("while I was finishing my
   certification to become a Metaverse real estate agent..."), then the news in one run-on sentence, the "and because
   [company] already knows what we're all thinking..." turn, then the promise: "In today's video we'll break down X,
   look at how it actually works under the hood, and find out if it's the future of Y or just [callback joke]."
2. **Date + title card, ~65 s**: "It is September 25th, 2026, and you're watching **[Your show name]**." Title card on that line.
3. **History / context, 65 to 137 s**: "Now, this isn't [company]'s first attempt..." with an archival year label ("2018"), a stamp ("DISCONTINUED"), a punchline.
4. **How it works (the technical core), 137 to 198 s**: one long **diagram build** in sync with the narration, then the catch ("But ironically...").
5. **Rapid-fire product news, 198 to 277 s**: specs + price stickers ("$1,300", "$449"), famous-people B-roll with dry asides, one "one more thing".
6. **Sponsor, 277 to 332 s (~16%)**: segue from the last topic ("But if you'd rather not wait until December for... you can build... today with **[Sponsor]**"), a mini story told through the product's screen recordings.
7. **Outro, 8 s**: "This has been [Your show name], thanks for watching, and I will see you in the next one." Title card + "link below" sticker.

**Voice rules**: deadpan, never hype words; a joke every ~10 to 15 s, usually as a hard-left turn at the end of a
factual sentence; callbacks to the cold-open joke at the end of the intro; specific numbers and names always;
pop-culture comparisons; mild irreverence, but punch at companies and the powerful, not at groups of people. Keep
sentences long and rolling. The VO carries all the information; visuals carry the jokes.

## 3. Visual devices (engine function -> when)

| Device | Engine | Use it when the VO... |
|---|---|---|
| Kinetic cold-open words on black | `kinetic_words()` | first 1 to 2 s, before the first image |
| Article/doc bursts in with a fisheye | `Layer(anim="bulge")` | introduces a source |
| **Orange highlighter read-along** | real text: `wiki_doc(title, wikipedia_extract(title), highlight, p)` or `doc_card(wrap_text(text), phrase_spans(...))` | quotes or paraphrases a doc: sweep p 0 to 1 across the spoken words |
| Full-bleed footage + slow push | `fetch_footage.py` -> `video_bg(cut, 0)`; Commons photos -> `image_bg()` | describes an event, product, person (**the literal person/event**, section 0) |
| Logo slide-in + red block name | `Layer(img=logo, anim="slide_left")` + `sticker(name, "red_block")` | names a product the first time |
| Tweet stack (tilted, overlapping) | `tweet_card(name, handle, text, avatar=..., stats=...)` x2 to 3, tilts +-2 to 4 deg: X mark + profile pic + icon row always | "people online are saying..." |
| Headline card stack | `headline_card()` light + dark, stacked, offset | "reports say...", controversies |
| Cutout walking over a card | `cutout()` (make with `npx hyperframes remove-background` or rembg) | a person reacts to / owns the thing on screen |
| Reaction-face collage strip | `collage_strip()` | "everyone's reaction" |
| Meme cut-in (full frame, 0.5 to 1.5 s) | Giphy via `skills/split-animated-talking-head/scripts/fetch_giphy.py`, `bg=` frames | every punchline; most GIFs have BURNED-IN captions: put stickers on the opposite edge, never over them |
| Sticker text slapped on | `sticker(txt, style)`: `red_block` `starburst` `comic` `pink_plate` `price_box` `price_pop` `stamp` `name_plate` `quote` `year` `red_caps` | prices, names, years, one-word reactions ("BUT", "*GULP*", "FREE!") |
| Hand-drawn curved pointer | `curved_arrow()` | points at the exact UI element or line being named |
| Systems diagram that builds | `draw_diagram([DiagramItem...])`: purple frame + pixel caption, orange dashed box + labels, green/cyan/cream blocks, white arrows, **red arrows for the attack/fail path**, dropped-in icons | "the way it works is..." (one per video, 20 to 40 s) |
| Glitch cut | `Shot(glitch_in=True)` | ~1 in 5 cuts, on topic changes and punchline reveals, never every cut |
| Show title card | `title_card("<Your show name>", date)` | the date line + the outro |

Composition rules seen in every frame:
- Cards sit on the **near-black ground** `(14,14,16)`, centered or offset, never framed in a UI chrome.
- Overlaps are deliberate: the second card overlaps the first by ~15 to 25%, opposite tilt.
- Stickers are **big** (100 to 220 px text) and tilted -12 to +10 deg; they pop in with overshoot and then hold still.
- Brand marks are real (fetch with `skills/split-animated-talking-head/scripts/fetch_brand_asset.py`).
- Every beat lands **on the spoken word**: `at(WORDS, "word", after)`, max lead 0.1 s.

## 4. Pipeline

```bash
export PYTHONPATH="$PWD/skills/fireship-style-edit/templates"   # render.py imports fireship_engine from here
SK="$PWD/skills/fireship-style-edit"
WD=work/<slug>-fireship && mkdir -p $WD/{audio,assets/{shots,logos,cutouts,gifs,footage},frames,renders}
cp "$SK/templates/render_template.py" $WD/render.py
```

1. **Script** (section 2 formula, ~210 wpm, so a 5 min video is about 1,050 words). Record the VO, or generate it on
   your ElevenLabs voice, saved as `$WD/audio/voice.wav`. Jump-cut silences > 0.3 s (`ffmpeg silenceremove`, or for a
   source with no clean pauses: `silencedetect` at -30 dB, keep 0.14 s per gap, cut in Python) before transcribing.
2. **Words** -> `$WD/audio/words.json` (`[[word, start, end]]`), with the product/people names as the prompt:
   ```bash
   python3 lib/words.py $WD/audio/voice.wav --initial_prompt "<names, products>" --output_dir $WD/audio
   python3 -c "import json,sys;d=json.load(open(sys.argv[1]));json.dump([[w['word'].strip(),w['start'],w['end']] for s in d['segments'] for w in s['words']],open(sys.argv[2],'w'))" $WD/audio/voice.json $WD/audio/words.json
   ```
   Fix mishears first; every beat keys off it.
3. **Shot list**: walk the transcript, one Shot per ~2 s, one device per clause. Write it as a table
   (`time | VO words | device | asset`) before coding. Budget: ~1 meme per 15 s, 1 diagram, 3 to 6 doc highlights,
   4 to 8 tweet/headline stacks, stickers everywhere.
4. **Assets** (before choreography, literal first, section 0). Run these from `$WD`:
   - **Footage of the people/events named**:
     `python3 $SK/scripts/fetch_footage.py --search "<person> <event>"` -> `--id <id> --slug x` ->
     `--slug x --sheet --from A --to B` (**1 frame per second**; a 5 s sheet picks the wrong moments) ->
     `--slug x --cut START DUR [--crop x,y,w,h]` -> `video_bg("assets/footage/x_START.mp4", 0)`.
     A YouTube 403 means a stale yt-dlp: the script runs `yt-dlp -U` and retries. Prefer uploads < 10 min.
     News uploads often show the event as a picture-in-picture panel: measure it on one full-res frame and `--crop` it.
   - Free stills: Wikimedia Commons API (`generator=search&gsrnamespace=6`) -> `image_bg()`.
   - Docs: `wikipedia_extract("Prompt injection")` -> `wiki_doc()`; other sites: fetch the text with curl / the
     site's API and `doc_card(wrap_text(...))`. **Quote official docs verbatim** (exact sentences) for doc cards and
     code cards.
   - **Search YouTube for the announcement's own demos** (`"<product> demo"`): third-party explainers often have the
     literal UI shots. Check the uploader: a Fireship upload is banned footage even when it's the best match.
   - Logos (`fetch_brand_asset.py`), portraits for real tweeters (`fetch_figure.py`), Giphy memes, cutouts.
   - Build a contact sheet of everything and LOOK before choreographing.
5. **Author `render.py`**: `SHOTS = [Shot(t0, t1, bg=..., layers=[Layer(t0, t1, img=..., xy, tilt, anim)])]` with
   times from `at(WORDS, ...)`. Chain the post passes:
   `post=chain_posts(dead_frame_captions(WORDS, shots=SHOTS), punch_post(plan))` with `plan = plan_punch_cuts(SHOTS, WORDS)`.
6. **Preview**: `cd $WD && PREVIEW="1.0,5.2,..." python3 render.py` -> tile the frames and LOOK (dead frames,
   stacked text collisions, a sticker covering the thing it points at).
7. **Render + mux** (from `$WD`; launch all chunks in ONE background command so they don't die with the shell):
   ```bash
   N=$((DUR*30)); for i in 0 1 2 3; do RANGE="$((i*N/4)):$(((i+1)*N/4))" python3 render.py & done; wait
   python3 -c "from fireship_engine import mux; mux('frames/out','audio/voice.wav','assets/music_bed.mp3','renders/final.mp4')"
   ```
   Output: `work/<slug>-fireship/renders/final.mp4` (1920x1080, 48 kHz, -14 LUFS). Resume an interrupted render with
   `SKIP_EXISTING=1` and the same `RANGE` chunks.

Vertical version of this format: `fireship-style-short`.

To post it: upload `renders/final.mp4` with `POST https://mcp.creatoros.ca/v1/media` (or the MCP tools
`create_upload_link` / `upload_media_from_url`), then `create_post` / `POST /v1/posts` with `post_type: "long_video"`, only
when you say to.

## 5. Engine rules learned from full-length runs

- **Punch-in cuts are content-aware.** Pacing inside long shots = a hard cut to a tighter framing every ~2.2 s:
  `plan_punch_cuts(shots, WORDS)` + `punch_post(plan)`. Each segment is planned on its busiest frame: cards on the
  dark ground are centred and zoomed only as far as keeps the whole content box (and every sticker) in frame;
  full-bleed footage gets a centred zoom capped at 1.10 that still keeps the stickers in. Delete `punch_plan.json`
  after changing shots.
- **No dead frames.** Whenever the frame is empty while the narrator talks (a shot whose first sticker lands a beat
  after the cut), `dead_frame_captions(WORDS)` fills it with the spoken words as big kinetic captions. Better still,
  land the first element of every shot ON the cut (t0 of the shot), not a beat later.
- **Tweet cards** carry the X mark, profile pictures and the icon row; diagram labels are pixel 30 (18 is unreadable
  on a phone); headline cards 1200 wide; `mux()` outputs 48 kHz.
- **The funny cold open = the REAL viral moment of the news.** Search the news for what people were memeing, pull
  the clip, then build the gag on the actual frames: half-second sheet -> the exact second it happens -> a red circle
  + a stamp as it happens -> a 0.5 s reaction GIF. A real headline about the moment over a sweating GIF lands harder
  than any invented line.
- **Never pull 16:9 B-roll from your own older edits**: they carry their own baked-in stickers and graphics that
  contradict the current line. Vertical edits in phone mocks are fine as "our edits" footage.
- **Dark cards must not read as empty**: a card filled near the black ground (24,26,32) trips `dead_frame_captions`
  and the VO captions print over it. Card fills >= (34,37,46).
- **Glyphs**: the mono face has no box-drawing (├ └ │) or check marks: write file trees in ASCII (`|--`, `` `-- ``).
- **Code cards**: max ~6 lines of <= 50 chars at size 42+; long real lines get cut to short verbatim lines.
- **`at()` lookups**: `at()` silently returns `after` when the word is missing and fails on punctuation
  ("Like,", "So,"). Use a closest-match, punctuation-insensitive lookup that raises when the word isn't there
  (otherwise dozens of beats land early).

### Hybrid tutorial (camera parts edited, screen recording untouched)
- Edit ONLY the on-camera parts and leave the screen recording untouched. Find the seams by a brightness jump between
  camera and desktop frames, set `SEG_A` / `SEG_B` in `render.py`, clamp the shot that crosses a seam.
- Assemble with ffmpeg: edited frames for A and B, an `-ss` re-encode of the source for the screen segment, concat,
  then the original voice under loudnorm -14 LUFS.
- Use real file text (robots.txt, llms.txt, sitemap) in code cards, not tiny screenshots. Crop your own
  screen-recording clips for the stats beats.
- QA with seeked frames every 30 s (`fps=1/15,tile` on a long 1080p file gives a mostly black sheet: a false alarm).

### Keep-out zones (e.g. "nothing in the bottom left corner")
- Define `KEEP_OUT = (0, 720, 620, 1080)`; patch the engine's `_place` in `render.py` to move or shrink every layer out
  of it (decided once per layer so pops don't jitter) and alpha-clear the zone as a final guard. Do the same for your
  own graphic backgrounds (diagrams, title cards) with a pixel-level test (smallest up or right move). Footage and GIF
  backgrounds may still fill the frame.
- Keep a punch-in only if the content stays out of the zone, re-anchoring it on the zone's corner when that works.
  Check every 0.25 s with a small QA script.
- Lay diagrams out in the top 2/3 (y 60 to 705) instead of shrinking them; title-card wipes and the 2-frame glitch-in
  paint the whole frame, so clear the zone on those frames.

## Examples

**Example 1: news roundup from a VO**
User says: "Make a Fireship style video on the new keynote announcements, here's my voiceover."
Actions:
1. Make `work/<slug>-fireship/`, copy `templates/render_template.py` to `render.py`.
2. Jump-cut the VO silences, transcribe to `audio/words.json`, fix mishears.
3. Write the literal shot list (`time | exact VO words | what is literally on screen | source`).
4. Pull footage of the named people with `scripts/fetch_footage.py`, docs via `wikipedia_extract()`, logos, figures, memes; LOOK at a contact sheet.
5. Author `SHOTS`, preview, render in 4 `RANGE` chunks, `mux()` with your music bed.
Result: `work/<slug>-fireship/renders/final.mp4` (1920x1080, -14 LUFS).

**Example 2: hybrid tutorial**
User says: "Fireship-edit the on-camera parts of my tutorial, keep the screen recording."
Actions:
1. Find the camera/desktop seams by brightness jump, set SEG_A/SEG_B in `render.py`.
2. Edit only the on-camera segments in this style, then concat with the untouched screen segment and the original voice.
Result: one master with the edited intro/outro around the untouched screen recording.

## Troubleshooting

Error/Symptom: `fetch_footage.py` gets a YouTube 403.
Cause: stale yt-dlp.
Solution: the script runs `yt-dlp -U` and retries; prefer uploads under 10 min.

Error/Symptom: the footage cut lands on the wrong moment.
Cause: a coarse (5 s) contact sheet.
Solution: always build the sheet at 1 frame per second (`--sheet --from A --to B`) before `--cut`.

Error/Symptom: `ModuleNotFoundError: fireship_engine`.
Cause: `render.py` was copied into the workdir without the engine on the path.
Solution: `export PYTHONPATH="<pack root>/skills/fireship-style-edit/templates"` before running it.

Error/Symptom: punch-ins crop cards or stickers off the edge.
Cause: a stale punch plan after shots changed.
Solution: delete `punch_plan.json` and rerun `plan_punch_cuts(shots, WORDS)`.

Error/Symptom: VO captions print over a dark card.
Cause: card fill too close to the black ground trips `dead_frame_captions`.
Solution: card fills >= (34,37,46).

Error/Symptom: missing glyphs (boxes) in file trees or ticks.
Cause: the mono face has no box-drawing or check glyphs.
Solution: write trees in ASCII (`|--`, `` `-- ``).

Error/Symptom: parallel render chunks die halfway.
Cause: `nohup ... &` from a normal shell call dies when that shell exits.
Solution: launch all chunks inside ONE background command (`... & ... & wait`); resume with `SKIP_EXISTING=1` and the same `RANGE` chunks.

Error/Symptom: a QA tile sheet of a long 1080p file is mostly black.
Cause: `fps=1/15,tile` artifact, a false alarm.
Solution: QA with seeked frames every 30 s instead.

Error/Symptom: `GIPHY_API_KEY not set`.
Solution: `export GIPHY_API_KEY=<your key>` (developers.giphy.com).
