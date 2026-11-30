---
name: auto-captions
description: "Write a caption for every network from a video, in the brand's voice: what is said in the video plus Smarty's brand memory (voice, offers, keywords, rules), fitted to each network's limits (X 280, Threads 500, hashtag caps, YouTube title, link in bio where links don't work). Use when the user asks for captions, a caption for this video, hashtags, a YouTube title, or copy for TikTok, Reels, Shorts, X, LinkedIn. Shows the captions for review and nothing is posted; then hands off to schedule-post or auto-post."
metadata:
  version: "1"
  group: "Posty"
  title: "Auto Captions"
---

# Auto Captions

One video, one caption per network, in the brand's voice. Nothing is posted here: the owner reviews the copy,
then posts it with `schedule-post` or hands the video to Posty with `auto-post`.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## 1. Load the brand

`smarty_get`: voice (tone, words to use and avoid, examples), offers with links and DM keywords, audiences,
rules and topics to avoid. If the status isn't ready or the brain is empty, say so and offer the
`smarty-brand-kit` skill; you can still write from the video alone.

## 2. Get what the video says

Pick the first that works:
1. The user pasted a transcript or a summary: use it.
2. You can watch or hear the file yourself (a local file in Claude Code, an attachment you can read): transcribe it.
3. Otherwise let the server listen: get the video to a med_ id or URL (`upload_media_from_url`, or
   `create_upload_link` then `get_upload`), then `format_create` with `video_url`, `platforms` (the networks
   they post to), `captions: true`, the user's draft as `caption` if any, and `notes` = the brand voice, offer,
   link and words to avoid from step 1 (Format writes from what is said in the video and follows notes). Poll
   `format_get` with `job_id` until done; each output has its `caption`, `title`, `hashtags`. This also renders a
   video per network the owner can post later. Nothing is published.

## 3. Write (or polish) the captions

`format_specs` lists each network's caption rules: character limit and how it is counted, hashtag cap,
whether links are clickable, title limit. Then per network:
- **Instagram / Facebook:** hook first line, short paragraphs, a call to action. Links don't work in Instagram
  captions: if an offer has a DM keyword, end with "Comment <KEYWORD> and I'll send it" (`comment-to-dm` sets
  the funnel up). Up to 5 hashtags.
- **TikTok:** shorter, hook up front, up to 5 hashtags.
- **YouTube:** a title (searchable, not clickbait) and a description; Shorts keep it short.
- **X:** 280 weighted characters, no hashtag pile.
- **Threads:** under 500, conversational.
- **LinkedIn:** a professional angle, line breaks, the link in a first comment rather than the caption.

Follow Smarty's rules and avoid list. Never invent claims, numbers or prices that aren't in the video or the brain.

## 4. Check and show

Run `check_caption_length` on each caption and fix anything over. Show them per network in one block, with the
hashtags and the YouTube title, and ask for changes.

## 5. Hand off

- Post now or at a time: offer `schedule-post` (it uses `create_post`; LinkedIn and Instagram links can go in
  `first_comment`).
- Let Posty run it end to end (slot, covers, per-network renders): offer `auto-post` and pass the approved copy
  as `caption` / `title`.
