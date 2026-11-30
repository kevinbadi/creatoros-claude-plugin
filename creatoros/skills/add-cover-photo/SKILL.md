---
name: add-cover-photo
description: "Add a Cover Photo: set the cover (thumbnail) of a video post, from your own image, a frame of the video, or one Posty paints from your brand photos, when posting, on a scheduled post, or on an Agent Post. Use when the user says add a cover, set the thumbnail, use this image as the cover, pick a frame for the cover, or change the cover of my scheduled reel."
metadata:
  version: "1"
  group: "Posty"
  title: "Add a Cover Photo"
---

# Add a Cover Photo

The cover is what people see on the profile grid and in feeds before the video plays. Creator OS sends one cover to
every network that allows a custom one: Instagram (Reels cover), TikTok, Facebook, LinkedIn and YouTube long videos.
X, Threads and YouTube Shorts have no custom cover; they use a frame of the video.

## What you need

The video post (new, or a scheduled one) and one of:
- **Your image**: JPG or PNG, 9:16 for Reels / TikTok / Shorts (1080x1920), 16:9 for YouTube long videos (1280x720).
  Keep faces and text inside the centre 3:4, which is what the Instagram profile grid shows.
- **A frame of the video**: the moment, in seconds.
- **Nothing**: Agent Posts paints one from your Smarty brand photos.

## Steps

1. **Get the image in.** A public link: `upload_media_from_url { url }`. A file the user has: `create_upload_link`,
   send them the link, then `get_upload` for the med_ id.
2. **Pick where it goes:**
   - **A new post:** `create_post { ..., cover: <med_ id or URL> }`, or a frame instead:
     `cover_timestamp_ms` (Instagram and TikTok).
   - **A scheduled or draft post:** find it with `list_posts`, then `update_post { post_id, cover }`.
   - **An Agent Post** (Posty writes the copy and books the slot): `agent_posts_create { video_url, cover_url }`.
     Leave `cover_url` out and Posty paints a branded cover from your Smarty photos (`smarty_photos`; add some with
     `smarty_add_photos` if the library is empty).
3. **Check it** before it goes out: `get_post` shows the cover on each network. Posts already published can't change
   their cover on most networks; say so and offer to set it in the app.

## Tips for a cover that gets clicks

- One face with a clear expression, close up, plus 2 to 5 words of large text.
- High contrast against the feed; no small text near the edges (cropped on the grid).
- Match the hook of the video: the cover makes the promise, the first second keeps it.

## Common problems

- **Cover ignored on X / Threads / Shorts:** those networks don't take custom covers.
- **Grid crop cuts the text:** keep text in the centre 3:4.
- **Wrong shape:** a 16:9 image on a Reel gets letterboxed; send a 9:16 one.
