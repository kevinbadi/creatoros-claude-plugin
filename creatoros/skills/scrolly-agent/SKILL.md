---
name: scrolly-agent
description: Be Scrolly's brain on your own Claude. Use when scrolly_pending has work (the owner has no AI key in Smarty Keys, or brain "agent"), or to research a Content Rewards campaign, creator, brand or niche before clipping it. Watch each found video through its frame sheets and send scrolly_submit_analysis, then write a study's playbook (moments to clip, footage to download, formats, edits, hooks, on-screen text, captions) with scrolly_submit_playbook so Clippy's first clips already follow what wins.
metadata:
  version: "1"
  group: "Scrolly"
  title: "Scrolly Agent Mode"
  beta: "true"
---

# Scrolly on your own agent

Scrolly finds the best-performing short videos for a topic, campaign, creator or niche and works out
why they won. The Creator OS server does the free part: TikTok searches, downloading, measuring cuts,
loudness and words per minute, transcripts, the creator's usual views, top comments and frame sheets.
The thinking is yours (or the owner's AI key, when they saved one in Smarty Keys). Nothing is billed
to anyone but you.

## 1. Start a study (optional)

Before a campaign launches, study it:

- `scrolly_study_create { campaign_id }` for a Content Rewards campaign (`rewards_campaigns` lists
  them; its brief and its own top approved clips join the study), or `{ autopilot_id }` for a Clippy
  autopilot (its campaign is used), or `{ subject, kind: "creator" | "brand" | "niche", queries }`.
- A campaign autopilot gets a study automatically when it is created or switched to a campaign.
- Good `queries` are what viewers type: "kai cenat gta 6", "gabby golf girl", "first press podcast".
  Default: the subject, the brand and the brief's hashtags.

The study searches, then watches up to `watch_limit` videos (the campaign's winners first).

## 2. Watch the videos

`scrolly_pending` returns `videos` waiting for you. For each:

1. Open every image in `frame_sheets` (in claude.ai or any client that can't open image links, call
   `scrolly_watch_video { video_id }`: it returns the sheets as images). Each sheet is the video at 2 frames a second, and each frame
   is stamped with its second. Read the transcript, `measured` (cuts and cut times, loudness, words
   per minute), the numbers (views against followers, `outlier_x` = views against the creator's usual
   views) and the top comments.
2. Send `scrolly_submit_analysis { video_id, analysis }` following `analysis_rules`:
   - Find the hook second and say what we see, hear and read in it.
   - Find the payoff.
   - Copy the on-screen text exactly.
   - Write one honest line on why it travelled.
   - Add the style tag, the beats and what to steal.

Be concrete and specific. "Engaging content" is not a reason.

## 3. Write the playbook

When a study's videos are all watched, it shows under `studies` with `inputs`: the campaign brief and
every breakdown. Write the playbook (`playbook_rules`) and send
`scrolly_submit_playbook { study_id, playbook }`:

- **moments**: what to look for in long videos, specific to this campaign.
- **sources**: what footage to download.
- **formats**: name, layout and length.
- **edit**: pacing, captions, effects and audio.
- **hooks**: patterns, plus 8 to 12 examples written the way the winners write them. Casual, never a
  headline, and never give away a result.
- **on_screen_text**, **post_captions** and **avoid**.
- **evidence**: video ids.

Rules:
- The campaign's own winners count most, because they are what the brand already pays for.
- Nothing may break the brief.
- No em dashes.

Clippy reads the newest playbook in its scout, editor and scoring prompts for every autopilot on that
campaign. `clipper_pending` also returns it as `autopilot.playbook`, so your clip picks follow it too.

## 4. Make one like this

`scrolly_script { video_id }` without an AI key answers `agent_writes` with a brief. Write the script
yourself as `{ title, hooks, script: [{ t, say, show, text_on_screen }], edit, caption, film_this }`,
then call `scrolly_script { video_id, script }` to save it.
