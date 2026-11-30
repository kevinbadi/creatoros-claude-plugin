---
name: reverse-engineer-video
description: "Break one TikTok down frame by frame: the hook (the second it lands, what we see, hear and read), the structure and beats, the retention tricks, the audio, what the comments react to, why people share it and what to steal. Use when the user pastes a TikTok link and says reverse engineer this, why did this go viral, break this video down, or what's the hook here. Ends with a clear teardown and a short list of things to steal."
metadata:
  version: "1"
  group: "Scrolly"
  title: "Reverse Engineer a Video"
  beta: "true"
---

# Reverse Engineer a Video

Turn one video into a teardown the user can copy: what happens in each second and why it holds people.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## 1. Send the link to Scrolly

1. If it's a short link (vm.tiktok.com), open it to get the full `tiktok.com/@name/video/<id>` link.
2. `scrolly_feed` with `filter: "all"` first: if Scrolly already watched this video (match the video id in the
   URL), use that card and skip to step 4.
3. Otherwise tell the user it uses one of today's Scrolly watches, then `scrolly_watch_link` with `url`. It returns
   the video's `id`.

## 2. Wait for the watch

Poll `scrolly_get_video` with `video_id` every minute or so. `queued` and `working` mean it's still watching
(usually 2 to 5 minutes); `ready` means the breakdown is done; `awaiting_agent` means you write the analysis (step
3); `failed` gives the reason. If it fails (a private or deleted video), offer `virality_score` with
`video_url` = the link (a hook score, fixes and 3 better hook lines) instead.

## 3. Finish the watch if it's waiting on the owner's agent

If the video sits in `scrolly_pending` (no AI key in Smarty Keys), you are the analyst. Load the `scrolly-agent` skill (`skills_get`), step 2, and follow it: `scrolly_watch_video` with
`video_id` to see its frame sheets, then `scrolly_submit_analysis` with `video_id` and `analysis` following
`analysis_rules`.

## 4. Read the full breakdown

`scrolly_get_video` with `video_id`: the card plus the timed transcript, every cut time and the key frames.

## 5. Report

- **The numbers:** creator (@handle, followers), views, `outlier_x` against their usual, share and save rates.
  Credit and link the original. Only numbers the tool returned.
- **Hook:** the second it lands (`hook_s`), its type, and what we see, hear and read in it.
- **Structure:** the beats with their seconds, and the payoff (`payoff_s`).
- **Retention tricks:** the devices that keep people watching, cuts per minute and words per minute.
- **Audio and emotion:** the sound, how many videos use it, the feeling it leaves.
- **Comments:** what the top comments react to, and why people share it.
- **What to steal:** 3 to 5 concrete moves, plus how hard it is to copy and what it needs.

Offer `/make-one-like-this` for their version, `/steal-this-edit` to give the edit to Clippy, or `scrolly_react`
`like` to steer Scrolly towards this style.
