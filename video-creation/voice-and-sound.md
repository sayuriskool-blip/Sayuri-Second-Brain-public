# Voice and sound

## Computer voices
**Don't use the free ones on snowball (Qwen3-TTS, Chatterbox).** Sayuri heard the result and disliked it. We had chosen them with an automatic naturalness score that rated all of them 4.0 to 4.5 out of 5, so that score is useless for choosing.

**Choose from blind listening tests instead:** people hear two voices and pick the more natural one. [Artificial Analysis](https://artificialanalysis.ai/text-to-speech/leaderboard), 118 voices, Dec 31, 2026:

| Voice | Place | Score |
|---|---|---|
| Qwen-Audio-3.1-TTS-Plus (paid; not the free Qwen above) | 2 | 1366 |
| ElevenLabs Eleven v4 | 6, level with 3 to 5 | 1343 |
| Fish Audio Drama 3, best with open files | 14 | 1286 |
| Kokoro (free) | 77 | 1062 |
| Chatterbox (free) | 97 | 1024 |

The free Qwen3-TTS model itself is not in the part of the list we read.

- **Try first: ElevenLabs Eleven v4.** It is in the leading group, needs no installing, and has [ready-made skills for agents](https://github.com/elevenlabs/skills). Free to test; use in ads needs a paid plan, from $6 a month. [ElevenLabs](https://elevenlabs.io/pricing), Dec 31, 2026
- **Drama 3 is too big for snowball as published** (35 billion parameters, 24 GB card), and its licence has its own terms.
- **Let Sayuri hear two or three voices on the real script before building anything around one.**
- A human voice taught better than a machine voice in 6 of 7 experiments, many of them old. [Mayer](https://www.unh.edu/teaching-learning-resource-hub/sites/default/files/media/2023-06/itow-research-based-principles-for-designing-multimedia-instruction-mayer.pdf)

## Sound and picture together
Sayuri praised how well these fit, in 26 short videos:
- **One list of times drives both,** so they can't drift apart.
- **Every visible hit has its own sound, and every sound a visible cause** in the same frame.
- **No two hits exactly alike:** change pitch, length and volume a little.
- **Left and right follow the picture.** Go nearly silent just before the big moment.

## Mixing
- **Put most of a hit's energy above 150 Hz,** or a phone plays almost nothing.
- **Run speech recognition on the finished video.** It caught a knock hiding a spoken word that the level meters had missed.
- **Google recommends sound in Shorts ads:** over 20% more conversions. [Google](https://support.google.com/google-ads/answer/16041697)

## Loudness
- **Export at -14 LUFS with peaks under -1.** [Spotify](https://support.spotify.com/us/artists/article/loudness-normalization/) plays at -14. We found no official number from TikTok, Instagram, Facebook or YouTube.
- **Measure the finished MP4,** because packing the sound changes the peaks. How to get there: [command](ffmpeg-commands.md#loudness-for-social-media--14).
