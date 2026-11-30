---
name: trending-audio
description: "Find the sounds trending on Instagram Reels right now, or search the music and original sound catalog for one that fits a video, then post the Reel with that audio attached. Use when the user asks what audio is trending, find a sound for my reel, trending songs on Instagram, or what music should I use."
metadata:
  version: "1"
  group: "Scrolly"
  title: "Trending Audio"
  beta: "true"
---

# Trending Audio

The right sound for a Reel, from Instagram's own catalog.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## 1. The account

`list_accounts` for an Instagram account. Audio search needs it connected with Facebook Login; if the tool says so,
ask the user to reconnect Instagram choosing Facebook.

## 2. What's trending

`instagram_audio` with `audio_type: "music"` and no `q`: the current trending tracks. Then `original_sound` for
trending sounds from other Reels.

## 3. Search for a fit

When the video has a mood or topic, search: `instagram_audio` with `q` ("upbeat", "lofi", a song or artist).
`audio_id` gives one track's details.

## 4. Pick

Show 5 options with why each fits (mood, tempo, how trending). Business accounts can only use cleared music: say so if
a pick might not be available to them.

## 5. Post with it

`create_post` for the Reel with `instagram: { audioConfiguration: { audioId: "<id>" } }` (and the usual caption,
media, schedule). Confirm before posting.
