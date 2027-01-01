---
type: idea
level: decided, for later
kind: personal
topic: Computer and AI tools
description: "Let AI properly watch a video or reel from a link, instead of failing to open it or looking at a screenshot every few seconds."
---

# Agents that really watch videos

- It should save time and usage: take an existing transcript when there is one, otherwise transcribe the sound, and look at the picture only when it adds something. Switching to a model that takes video is fine.
- Candidate: github.com/bradautomates/claude-video on its `local` setting. Test it first, because people report problems on Windows and with ffmpeg 9, which snowball has.
- Transcribing the sound of 13 reels on snowball worked, 4 to 16 seconds each.
