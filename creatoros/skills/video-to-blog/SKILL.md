---
name: video-to-blog
description: "Turn a video into a blog article draft: a YouTube video, a Clippy clip or run transcript, or a video Scrolly watched. Use when the user says turn my video into a blog post, repurpose this YouTube video, write an article from my podcast, or blog this clip. Pulls the transcript, finds the search keyword the video answers, and writes a real article (not a transcript dump) in the brand's voice, saved as a draft."
metadata:
  version: "1"
  group: "SEO"
  title: "Video to Blog"
---

# Video to Blog

A video already holds the ideas and the voice. Turn it into an article people would search for.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## 1. Get the transcript

Ask which video, then:
- **The user's YouTube video (a link):** there is no Creator OS transcript tool for a YouTube link. Read the
  transcript with your own tools (in Claude Code, yt-dlp subtitles; otherwise ask the user to paste it from
  YouTube's "Show transcript").
- **A Clippy run waiting for picks:** `clipper_get_transcript` with `run_id` (from `clipper_pending`; read long
  streams in parts with `from_s` / `to_s`). It only works while the run waits for picks.
- **Any other Clippy run:** `clipper_list_runs`, then `clipper_get_run` for its clips, and `clipper_get_clip` with
  `clip_id` for each clip's transcript. That covers the clipped moments, not the whole source.
- **A video Scrolly watched:** `scrolly_feed` to find it, then `scrolly_get_video` with `video_id` for the timed
  transcript and the breakdown. That's someone else's video: use it as research only, write the user's own
  take, credit and link the creator, and never copy their words as if they were the user's.

## 2. Find the article in it

Read the transcript and pick the one question it answers best. Turn it into a target keyword the way people
search for it, and check page 1 with `seo_serp` (format that wins, what's missing). If the video covers
several topics, offer one article per topic.

## 3. Check the blog and the brand

`blog_list_sites` (pass `account_id` / `blog_id` if several), `blog_list_articles` (`limit` 50, follow `cursor`):
no article already on this keyword (else offer `/refresh-article`), and related posts to link to.
`smarty_get`: voice, offers with links, FAQs.

## 4. Write

- Restructure, don't transcribe: an intro that answers the question, `<h2>` sections in a logical order, steps
  and examples from the video, quotes only where the exact words carry weight (the user's own video only).
- Cut filler, repetition and spoken asides. Fix names the transcript misheard.
- Add what page 1 covers and the video skipped, from sources you opened.
- Embed or link the video near the top if it's the user's own (a plain link in a `<p>`).
- FAQ section (`<h2>`, then `<h3>` questions), 3 to 5 internal links, the offer link.
- HTML only, no `<h1>`.

## 5. Save as a draft

`blog_create_article` with `title`, `body_html`, `slug`, `excerpt` (150 to 160 characters), `tags`, and
`image_url` + `image_alt` if there's a thumbnail or cover the user owns (Shopify: also `seo_title`,
`seo_description`). No `publish`, no `publish_date`: it stays a draft.

## 6. Report

The keyword, title, slug, word count, article id, and which parts of the video it used. Publishing or
scheduling needs the user's yes: offer `/publish-schedule`.
