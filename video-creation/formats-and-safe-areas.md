# Formats and safe areas

**Default: 1080 × 1920 (9:16), MP4, H.264, 30 frames a second or fewer, all words inside the box below.**

## Vertical safe areas
Apps cover the edges with buttons and text. Pixels to keep clear at 1080 × 1920. These are published for ads; we found no official numbers for normal posts.

| Platform | Top | Bottom | Left | Right | Source |
|---|---|---|---|---|---|
| YouTube Shorts | 288 | 672 | 48 | 192 | measured in Google's [template](https://services.google.com/fh/files/misc/youtubesafezoneoverlay_vertical_final.png), Dec 30, 2026 |
| Instagram and Facebook Reels | 269 (14%) | 672 (35%) | 65 (6%) | 65 (6%) | [Meta](https://www.facebook.com/business/ads-guide/update/video/instagram-reels) |
| TikTok | 240 | 660 | 120 | 120, and 300 below y 840 | measured in TikTok's template from [this page](https://ads.tiktok.com/help/article/tiktok-auction-in-feed-ads), Dec 30, 2026 |

**One box that fits all three: x 120 to 780, y 288 to 1248 (660 × 960).** Keep words, logos and the important part of the product inside it.

- **On TikTok the free area shrinks** with longer captions and extra buttons. Use the template for that ad type. TikTok, same page
- **Meta ads with a legal note** need 768 px clear at the bottom, so end at y 1152. [Meta](https://www.facebook.com/business/help/980593475366490), read Dec 30, 2026; the page needs a login now

## The first frame in Instagram's profile
The profile grid shows only y 240 to 1680 of 1920. Words starting at y 236 to 240 were clipped, a start at y 320 worked. Never start above y 300. See it first: [command](ffmpeg-commands.md#checking-without-watching).

## What each platform takes

| Where | Shape and size | Limits |
|---|---|---|
| [TikTok ads](https://ads.tiktok.com/help/article/tiktok-auction-in-feed-ads) | 9:16, at least 540 × 960 | 500 MB, up to 10 min; [21 to 34 s does best](https://ads.tiktok.com/business/en/guides/video-advertising-guide) |
| [Reels ads](https://www.facebook.com/business/ads-guide/update/video/instagram-reels) | 9:16, Meta suggests 1440 × 2560 | up to 15 min, 4 GB, 44 characters of main text, steady frame rate |
| [YouTube Shorts](https://support.google.com/youtube/answer/15424877) | vertical or square | up to 3 min; over 1 min with a copyright claim is blocked |
| [YouTube Shorts ads](https://support.google.com/google-ads/answer/16041697) | vertical | only the first 60 s play in the feed; 10 to 30 s if you want an action |
| [LinkedIn ads](https://www.linkedin.com/help/lms/answer/a424737) | 4:5 suggested (720 × 900), or 9:16 | 75 KB to 500 MB, under 30 frames a second, SRT captions |
| [Apple app preview](https://developer.apple.com/help/app-store-connect/reference/app-preview-specifications/) | exact size per device | 15 to 30 s, 500 MB. [Only what is inside the app](https://developer.apple.com/app-store/app-previews/), starts muted |
| [Google Play](https://support.google.com/googleplay/android-developer/answer/9866151) | a YouTube link | the first 30 s may play by itself, muted; show the core in the first 10 |
