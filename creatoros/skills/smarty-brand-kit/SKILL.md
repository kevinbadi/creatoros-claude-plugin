---
name: smarty-brand-kit
description: Fill a Creator OS workspace's Smarty (the brand agent) from the owner's computer and words. Use when the owner asks to find their logos or photos of themselves on their computer and give them to Smarty, to teach Smarty about the brand, or to set up Smarty for a workspace. Finds the files, shows the owner what it picked, uploads them, adds them to Smarty's photo library with what each one is, and teaches Smarty the brand from their links and notes.
metadata:
  version: "1"
  group: "Smarty"
  title: "Brand Kit"
---

# Smarty brand kit (from the owner's computer)

Smarty is the brand memory every Creator OS agent reads: Clippy's hooks and titles, Posty copy and
covers, comment and DM replies. Each workspace has its own Smarty, so a golf page and a comedy page don't
share one brain. Call `workspaces_list` first: with several workspaces, ask which brand or page this is for and pass
`workspace=<id>` to every tool below, so the photos and brand memory land in the right one.

You run on the owner's computer (Claude Code), so you can look for the files yourself. These are personal
photos: never upload anything the owner hasn't seen in your list and said yes to.

## 1. Find candidates

Search the usual places, newest first, images only (png, jpg, jpeg, webp, heic, svg):
- `~/Desktop`, `~/Downloads`, `~/Documents`, `~/Pictures`, plus any folder the owner names.
- On macOS Spotlight is fastest: `mdfind -onlyin ~ 'kMDItemFSName == "*logo*"c'` for logos, and for
  photos `mdfind -onlyin ~/Pictures 'kMDItemContentTypeTree == "public.image"'`.

Logos: file names with logo, wordmark, icon, brand, or the brand's name; prefer PNG or WebP with a
transparent background (Clippy can only draw PNG / WebP logos on clips). SVG is fine for the library, but
also look for a PNG export.

Photos of the owner: look at the images (open them) and keep clear, well-lit photos of the owner
themselves: different outfits, poses and expressions, some with empty space beside them for headline
text. Skip screenshots, group photos where they're not the focus, other people's photos, and anything
private. 10 to 30 good photos beat 200 random ones.

Convert HEIC to JPG first (`sips -s format jpeg in.heic --out out.jpg`). Skip files over 15 MB.

## 2. Confirm with the owner

Show the list grouped as logos, photos of you, products, places, each with its path and one line of
what it is. Ask which to keep. Upload only what they approve.

## 3. Upload

1. `create_upload_link` with `filenames`: one name per approved file (up to 50 per call).
2. PUT each file to its `upload_url`:
   `curl -sS -X PUT "<upload_url>" -H "content-type: image/png" -H "x-filename: logo.png" --data-binary @"/path/to/logo.png"`
   (content-type to match the file: image/png, image/jpeg, image/webp, image/svg+xml).

## 4. Add to Smarty with what each one is

`smarty_add_photos` with `photos: [{ upload_id, kind, note, name }]`:
- `kind`: `logo`, `person` (the owner), `product`, `place` or `other`.
- `note`: what it is in a few words: "main logo, white on transparent", "me on stage at VidCon",
  "our hoodie, front".

Smarty tags each one within seconds: outfit, pose, expression, framing, background, where text fits.
Check with `smarty_photos` that they're `ready`. Fix a wrong kind or tag by asking the owner, then the
web app's Brand photos panel or the API (`PATCH /v1/smarty/photos/{id}`).

## 5. Teach Smarty the brand

`smarty_get` to see what it knows. Fill the gaps with `smarty_learn`:
- `website` and `urls`: the site, link in bio, product pages, an About page.
- `notes`: the owner's own words: what the page is, who it's for, how it talks, what it never says.
  For a clip page that's the niche, not a company: "Golf clips for weekend golfers. Funny, a little
  trash talk, never mean. No gambling promos."

It only adds to what's there. To change or remove something, edit the brain from `smarty_get` and send
it whole with `smarty_update`.

## What it's used for

- Clippy: hooks and titles in the page's voice, its rules, and with `design.brand_logo` the logo on clips.
- Posty: captions, and covers built from the photos of the owner whose expression fits the hook.
- Replies to comments and DMs: the voice, the offers and their links.
