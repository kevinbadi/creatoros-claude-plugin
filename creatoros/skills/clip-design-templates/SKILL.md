---
name: clip-design-templates
description: "Pick how Clippy's clips look: a niche editing template (comedy, podcast, gaming, golf) or a caption and hook design (preset, font, colours, caption position, words per line, highlight, hook title, cut silence, GIFs, logo), set on a run, an autopilot or a single clip, plus attaching an editing style to a Clippy agent. Use when the user says change my caption style, make the captions bigger, use the gaming template, add my logo, set up the look of my clips, or give Clippy this editing style."
metadata:
  version: "1"
  group: "Clippy"
  title: "Clip Design and Templates"
---

# Clip Design and Templates

Two layers decide how a clip looks. A template is a whole recipe for a niche (style, layout, length, what to look
for, the design). A design is the caption and hook look. Anything you set yourself wins over the template.

## What you need

- A run, an autopilot or a clip to style. Several workspaces: `workspaces_list`, then pass `workspace` to each tool.

## Steps

1. `clipper_designs`. It returns the templates (each with an example clip), the presets with their full settings,
   the fonts, the default and the styles and layouts. Show the user the options that fit their niche.
2. Pick a template by niche:
   - `podcast`: podcasts, interviews, talk shows. Follows the speaker, splits the screen when two trade lines.
   - `comedy`: stand-up and sketches. Big captions mid-screen, setup and punchline in one clip.
   - `gaming`: Twitch / Kick streams, gameplay on top, facecam below, captions on the seam.
   - `golf`: shots in the whole frame, on-course drama following the speaker (still being tuned).
3. Pick or tweak the design (the `design` object, colours `#RRGGBB`):
   - `preset`: `bold_pop` (default), `clean`, `karaoke_box`, `comic`, `gamer`, `neon`, `headline`, `marker`.
   - `font`: e.g. `montserrat_bold`, `poppins_black`, `tiktok_sans_bold`, `anton`, `bebas_neue`, `bangers`,
     `luckiest_guy`, `permanent_marker` (full list in `clipper_designs`).
   - Captions: `size` (40 to 140), `text_color`, `highlight_color` (the spoken word), `outline_color`, `outline`
     (0 to 12), `box` (a box behind the spoken word), `position` (`top`, `middle`, `bottom`), `uppercase`,
     `words_per_line` (1 to 6), `animation` (`pop` or `none`).
   - Hook title: `hook` (on or off), `hook_seconds`, `hook_color`, `hook_background` (`""` for none).
   - Edit: `cut_silence` (cut dead air), `gifs` (reaction GIFs on big moments), `fps` (30 or 60).
   - Logo (autopilots): `logo: { url, width, y }` with an https PNG / WebP (width 0.2 to 1 of the frame, default
     0.42; y 0 to 0.9 down, default 0.8), or `brand_logo: true` for the workspace's own logo from Smarty.
4. Apply it where it belongs:
   - New autopilot: `clipper_autopilot_create { template, design, ... }`.
   - Existing autopilot: `clipper_autopilot_update { autopilot_id, template, design }`. Applies to new clips.
     `design: { logo: null }` removes a logo.
   - One-off run: `clipper_clip_stream { source_url, template, design }`. Anything else sent (`style`, `layout`,
     `min_s`, `max_s`, `goals`) wins over the template.
   - Clips rendered on the user's machine: `clipper_import_clips { clips, template }`.
   - One finished clip: `clipper_revise_clip { clip_id, design }` (see the reedit-a-clip skill).
5. Optional editing style: to make an agent edit a certain way on every clip (cuts, pacing, zooms, b-roll, sound),
   `clipper_autopilot_list` to find it, then `clipper_add_skill { autopilot_id, name, skill_md }` with the full
   SKILL.md (up to 20,000 characters, up to 5 per agent, the same name replaces it). Ask before replacing one.
6. Check the result: `clipper_get_clip` on the next finished clip and look at a frame in the first second (hook) and
   a few seconds in (captions). Adjust and repeat.

## What to tell the user

The template and design now in use, where it applies (new clips only, or one re-edited clip), and any logo or
editing style attached.

## Common problems

- `invalid_design`: a colour isn't `#RRGGBB`, or `position` isn't top, middle or bottom.
- Captions cover a face or the gameplay: move `position`, lower `size` or `words_per_line`.
- A campaign brief asks for its logo: use its watermark file as `logo`, never a logo the brand didn't give.
