---
name: steal-this-edit
description: "Rebuild one video's editing style as a SKILL.md (cuts and pacing, captions, zooms, b-roll, on-screen text, sound) from Scrolly's breakdown of it, then give it to a Clippy agent so its clips are edited that way. Use when the user says steal this edit, edit my clips like this, copy this style, or give this edit to Clippy. Ends with the SKILL.md (ready to download) and, on a yes, the style added to the chosen Clippy agent."
metadata:
  version: "1"
  group: "Scrolly"
  title: "Steal This Edit"
  beta: "true"
---

# Steal This Edit

Turn the edit of one winning video into a style a Clippy agent follows.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## 1. Get the breakdown

The video must be one Scrolly watched. Find it with `scrolly_feed` (`filter: "all"`, match the link), or take the
`video_id` the user picked. No breakdown yet: run `/reverse-engineer-video` first.

`scrolly_get_video` with `video_id`: duration, cuts per minute and every cut time, loudness, words per minute, the
timed transcript, on-screen text, hook and payoff seconds, structure, retention devices, audio, beats, key frames
and `style_tag`.

A ready editing study may already hold this style: `scrolly_study_get` returns each playbook style with a
`skill_md`. Use that when it matches.

## 2. Write the SKILL.md

Describe only what the breakdown shows, with its real numbers. Keep it under 80 lines:

```
---
name: <style-slug>
description: "<one line: the look and when to use it>"
---
# <Style name>
Seen on: <@creator, link>
## Structure        (hook in the first N s, beats, payoff, length)
## Pacing           (a cut every N s, where cuts land, dead air removed or not)
## Captions         (position, words per line, case, highlight, colour)
## On-screen text   (hook text, labels, when it appears)
## Zooms and framing (punch-ins, crop, split screen)
## B-roll and overlays (what, how often, how long)
## Sound            (voice level, music or sound, effects)
## Avoid
```

No em dashes. Credit the original creator. Leave out anything Clippy can't do from a source video (a scene the
creator must film): list it under a "Needs the creator" line instead.

## 3. Show it and offer the download

Show the full SKILL.md in a code block so the user can copy it, and offer to save it as a file
(`<style-slug>/SKILL.md`) if your client can write files.

## 4. Give it to a Clippy agent

1. `clipper_autopilot_list`: show each agent (name, creators it watches, campaign, posting on or off). Ask which
   one. An agent holds up to 5 skills.
2. If the agent works a Content Rewards campaign, check the style doesn't break its brief (`rewards_campaign_get`).
3. On a yes, call `clipper_add_skill` with `autopilot_id`, `name` (the style name) and `skill_md`.

## 5. Report

Say which agent got the style and that its next clips follow it. Offer to check its next clips with
`clipper_list_clips`, or `/make-one-like-this` to film one in the same style.
