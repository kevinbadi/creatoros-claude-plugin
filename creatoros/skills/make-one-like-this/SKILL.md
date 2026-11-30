---
name: make-one-like-this
description: "Take a video Scrolly found and write the user's own version of it, for their brand: 3 hooks, a timed script (what to say, what to show, on-screen text), how to edit it, what to film and a caption. Use when the user says make one like this, script my version, how would I do this for my brand, or remake this video. Ends with a script saved on the video, ready to film."
metadata:
  version: "1"
  group: "Scrolly"
  title: "Make One Like This"
  beta: "true"
---

# Make One Like This

Keep what made the original work (the hook type, the structure, the pacing) and swap in the user's brand, offer
and voice.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## 1. Pick the video

Take the `video_id` the user picked, or find it in `scrolly_feed` (match the link; `filter: "liked"` or `"made"`
narrows it). It must be a watched video with a breakdown; if not, run `/reverse-engineer-video` first.

Ask for an angle if the user has one: a product, an offer, a story or a moment to use. That goes in `notes`.

## 2. Ask Scrolly to write it

`scrolly_script` with `video_id` and `notes` (optional). It marks the video "make" and uses Smarty's brand memory.

- **With the owner's AI key** (Smarty Keys), it answers with the script. Go to step 4.
- **Without one**, it answers `agent_writes` with a brief. You write it (step 3).

## 3. Write it yourself (when the answer is agent_writes)

1. Read the brief it returned. `scrolly_get_video` with `video_id` for the timed transcript, hook second, beats
   and on-screen text if the brief is short on them.
2. `smarty_get` for the voice (tone, words to use and avoid, examples), offers with links and DM keywords, and the
   audience's words.
3. Write `{ title, hooks, script: [{ t, say, show, text_on_screen }], edit, caption, film_this }`:
   - `hooks`: 3, the same hook type as the original, in the brand's voice. A plain intriguing sentence, never a
     headline, never giving away the payoff.
   - `script`: beat by beat with the second (`t`), timed like the original's beats, landing the payoff at about the
     same point.
   - `edit`: cut rhythm, captions, zooms and sound, matched to the original's numbers.
   - `film_this`: the exact shots, angles and props.
   - `caption`: in the brand's voice; add the offer's comment keyword if it fits.
   - No em dashes. Don't copy the original's words; copy its shape.
4. Save it: `scrolly_script` again with `video_id` and `script` = that object.

## 4. Show it

1. The original (credit the creator, link) and one line on what you kept from it.
2. The 3 hooks: recommend one.
3. The script as a table: second, say, show, text on screen.
4. The edit notes, what to film, the caption.

Offer `/steal-this-edit` so Clippy edits clips in the same style, or Posty (`agent_posts_create`) once they've
filmed and edited it.
