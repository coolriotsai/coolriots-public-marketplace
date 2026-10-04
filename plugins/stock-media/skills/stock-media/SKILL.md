---
name: stock-media
description: >-
  Use when searching for royalty-free stock media through the stock-media MCP server — stock photos
  and images, stock video / b-roll clips, background music tracks, or sound effects. Covers which
  provider to pick (Pexels/Pixabay for images & video, Jamendo for music, Freesound for SFX),
  reading the normalised results, handling licence/attribution, and handing a result URL to a
  downstream consumer such as Synthesia for video generation.
---

# Royalty-Free Stock Media (MCP)

This server searches four providers and returns one normalised shape. Tools are prefixed
`stockmedia_`. It is **read-only and stateless**.

## Pick the right tool

| Need | Tool | Provider(s) |
|---|---|---|
| A photo / still image | `stockmedia_image_search` | Pexels (default), Pixabay |
| Video b-roll clip | `stockmedia_video_search` | Pexels (default), Pixabay |
| Background music / soundtrack (full track) | `stockmedia_music_search` | Jamendo |
| Sound effect / sting / ambience | `stockmedia_sfx_search` | Freesound |
| Which providers are configured + licences | `stockmedia_providers_info` | — |

Provider default for images/video is **Pexels** (most polished); switch to **Pixabay** with
`provider:"pixabay"` for a larger pool or illustrations/vectors.

## The two rules that matter

1. **Results are ready to use.** Each item's `url` is a directly hotlinkable media file. Hand it
   straight to the next tool (e.g. `synthesia_asset_create`, or a Synthesia template image/video
   variable). Don't try to re-download and re-host it.
2. **Always carry the licence.** Every item has `license`, `license_url`, and a ready-made
   `attribution` string. Pexels/Pixabay don't require attribution; **Jamendo and Freesound are
   Creative Commons and generally DO** — surface `attribution` when you use their media.

## Reading results

`{ provider, media_type, query, total, item_count, items[], has_more }`. Each item:
`url` (hotlinkable file), `preview_url` (thumbnail), `page_url` (source), `width`/`height`,
`duration` (video/audio), `author`, `license`, `license_url`, `attribution`, `tags`,
`download_url` (audio, when a full download is permitted).

Paginate with `page` (+1) for images/video/sfx, or `offset`/`limit` for music. `has_more` hints
another page exists.

## Music vs SFX

- **Jamendo** (`stockmedia_music_search`) = complete songs for backgrounds. Search by `query` and/or
  mood `tags` (e.g. `tags:"uplifting corporate"`); order by `popularity_total` for safe bets. Prefer
  a track whose `duration` comfortably covers your video.
- **Freesound** (`stockmedia_sfx_search`) = short effects/samples. The `url` is a hi-quality MP3
  preview (fine to embed); the original file needs Freesound OAuth (`download_url` is null here).

## Errors

- A provider without a configured key returns a clean `isError:true` ("… is not configured");
  call `stockmedia_providers_info` to see what's available, or use another provider.
- `HTTP 401/403` from a provider means the key is wrong; `HTTP 429` means rate-limited — retry later.
- All of these are closed outcomes, not exceptions.

## Combining with Synthesia

Typical flow for a video: search b-roll / music here → take each chosen item's `url` →
`synthesia_asset_create(source_url=url, content_type=...)` → use the returned asset id (or the URL
directly) in a Synthesia video/template. Keep the `attribution` lines to credit CC media.
