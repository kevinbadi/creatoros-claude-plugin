---
name: add-cover-photo
description: "Add a Cover Photo: make a video's cover from what the video says and the creator's own Smarty assets. Reads the transcript, writes a hook in the brand voice, picks the Smarty brand photo whose expression fits, lays it out in the brand kit (colours, fonts, logo) and sets it as the cover on a new post, a scheduled post or an Agent Post. Use when the user says make a cover, add a cover, set the thumbnail, make a Reel cover for this video, or change the cover of my scheduled reel."
metadata:
  version: "2"
  group: "Posty"
  title: "Add a Cover Photo"
---

# Add a Cover Photo

The cover is what people see on the profile grid and in feeds before the video plays. This skill makes one that
fits the video: the hook comes from what the video actually says (its transcript), and the picture comes from the
creator's own Smarty library (real photos of them, tagged by expression and pose), laid out in their brand kit.
Creator OS sends one cover to every network that takes a custom one: Instagram (Reels cover), TikTok, Facebook,
LinkedIn and YouTube long videos. X, Threads and YouTube Shorts use a frame of the video instead.

You (the agent) do the thinking: transcript, hook, photo choice. `make_cover` only lays it out, so no AI runs on
Creator OS for this.

## What you need

- The video (a file, a link, an Agent Post or a Clippy clip).
- Smarty set up with photos of the creator (`smarty_photos`). None yet? Add some with `smarty_add_photos` (clear,
  front-facing, a few expressions), or use a frame of the video (step 4).
- The brand kit (colours, fonts, logo) from Agent Setup; without one the cover uses clean defaults.

## Steps

1. **Get the transcript.**
   - An Agent Post: `agent_posts_get` (its `transcript`). A Clippy clip: `clipper_get_clip` (its `transcript`).
   - A file on this machine: transcribe it locally (e.g. `whisper` or `faster-whisper` if installed), or read its
     captions file.
   - Nothing works: ask the user for the script or two lines on what the video is about.
2. **Read the brand.** `smarty_get`: the voice (tone, words to use and avoid), the audiences and their words, the
   offers. If the video sells or mentions an offer, the hook should point at that outcome.
3. **Write the hook.** One line of 2 to 6 words that makes the promise of the video (line1, the big text), and
   optionally a short second line that adds the twist or the number (line2). Plain words from the transcript and
   the audience's own language, no clickbait the video doesn't pay off. Write 3 options and pick the strongest, or
   show all 3 to the user.
4. **Pick the picture.**
   - `smarty_photos`: choose the photo of the creator whose tags fit the hook: expression (shocked, excited,
     serious, smiling) and pose matching the emotion, framing close enough to read on a phone, and "where text
     fits" leaving room for the hook. Prefer photos used less (`usedCount`).
   - No good photo: take a frame of the video where the creator's face shows the right emotion (locally:
     `ffmpeg -ss <seconds> -i video.mp4 -frames:v 1 frame.jpg`), upload it (`create_upload_link`, then
     `get_upload`), and use it as `image`.
5. **Make it.** `make_cover { line1, line2, photo_id }` (or `image: <med_ id>`; `logo: false` to leave the logo off).
   It returns a 1080x1920 cover as a `med_` id, framed on the face so it survives the 3:4 profile-grid crop.
   Show it to the user; on "change it", go back to step 3 or 4.
6. **Set it** once the user likes it:
   - A new post: `create_post { ..., cover: <med_ id> }`.
   - A scheduled or draft post: find it with `list_posts`, then `update_post { post_id, cover }`.
   - An Agent Post: `agent_posts_create { video_url, cover_url: <med_ id> }`.
7. **Check** with `get_post`: the cover on each network. Most networks can't change the cover of a post that's
   already published; say so and offer the text and image to set it in the app.

## A cover that gets clicks

- One face with a clear emotion, close up, plus 2 to 6 words of big text that make a promise.
- The cover makes the promise, the first second of the video keeps it: match the opening line.
- Not the same photo as the last few covers (it reads as a repost on the grid).

## Common problems

- **No photos in Smarty:** add some (`smarty_add_photos`) or use a video frame (step 4).
- **photo_not_found:** the id isn't in this workspace's library; list it again with `smarty_photos`.
- **image_not_uploaded:** `image` must be a `med_` id from an upload, not an outside link.
- **Cover ignored on X / Threads / Shorts:** those networks don't take custom covers.
