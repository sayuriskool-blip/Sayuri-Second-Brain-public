# Lettering and captions

## Rules from the BBC, Netflix and W3C
- **On screen for at least 0.3 seconds a word.** [BBC](https://www.bbc.co.uk/accessibility/forproducts/guides/subtitles/) Never under 5/6 of a second, never over 7 seconds. [Netflix](https://partnerhelp.netflixstudios.com/hc/en-us/articles/215758617)
- **At most 20 characters a second,** 17 for children, and 42 characters a line in a wide video. [Netflix](https://partnerhelp.netflixstudios.com/hc/en-us/articles/217350977)
- **Vertical video: up to 3 lines of about 25 characters.** Wide video: 2 lines. BBC, same page
- **Line height:** about 4.5% of the video's height when vertical (86 px at 1920), 7 to 8% when wide. That is the whole line, not the letters. BBC, same page
- **Contrast at least 4.5 to 1,** 3 to 1 for large text. [W3C](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html)
- Keep words inside the [safe area](formats-and-safe-areas.md#vertical-safe-areas).

## What went wrong for us
- **Keep the caption's place free for the whole shot,** also while the camera zooms. One ran under the logo.
- **Dark scenes need another text colour.** Brown on a dark room looked muddy.
- **Colour the picture first, then add the words,** so white stays white.
- **When a scene goes from dark to light, the light must arrive with the words.**
- **A small label over moving things:** choose light or dark letters from the blurred picture behind it.
- **FFmpeg's own text filter crashed with special brand fonts.** Captions made in the browser and laid on top worked.
- **Read automatic captions through.** Names and numbers go wrong.

Making them: HyperFrames, or Whisper with FFmpeg ([command](ffmpeg-commands.md#captions)).
