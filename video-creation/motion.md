# Motion

## Start here
- **Things start and stop softly.** Ready-made curves: 0.2, 0, 0, 1 (standard), 0, 0, 0, 1 (entering), 0.3, 0, 1, 1 (leaving). [Google Material 3](https://m3.material.io/styles/motion/easing-and-duration/tokens-specs), which now prefers springs. HyperFrames and Bob have easing built in.
- **Interface movement: 100 to 500 ms.** [Nielsen Norman Group](https://www.nngroup.com/articles/animation-duration/)
- **Film-like motion blur is a 180° shutter.** [RED](https://www.red.com/red-101/shutter-angle-tutorial) What it costs: [Bob](bob.md#speed).
- **Never more than 3 flashes in any one second.** [W3C](https://www.w3.org/WAI/WCAG22/Understanding/three-flashes-or-below-threshold.html)

## Characters and stop motion
- **Alive means:** a small wind-up before a move, squash and settling after it, blinks, eyes and head leading, feet that don't slide.
- **Stop-motion look:** a new pose every second frame. Render each pose once and show it twice; that halves the render time.

## Shivering from cold
- **Shaking the whole picture at random in all directions reads as an earthquake.** Sayuri said so about ours. Dec 30, 2026, 11:57 pm
- **Chattering teeth are one jaw:** only up and down, tiny (about 4 px of 1920), even and fast, in short bursts with rests, opening slowly and biting hard. A real recording had 13 taps a second, in pairs; we use every second one, 6.5 bites a second, because 24 pictures a second can't show 13. In a caption with two lines, the lower line can be the lower jaw. made this way Dec 30, 2026, 11:57 pm; Sayuri on Dec 31, 2026: "that's perfect"
- **Add the shake after rendering,** not in the 3D camera. Then a change takes seconds instead of a new render. same video
- **The exact recipe Sayuri wants to reuse** (1080 × 1920, 24 pictures a second): three bursts of 0.8, 0.95 and 1.2 s with about 0.3 s rest between them, each a bit stronger (0.75, 1, then full with louder teeth). One bite takes 0.154 s: 62% slow opening, 38% fast closing, 4 px at most, and the first and last bites of a burst are smaller. The picture is a hair larger during the shiver so no edge shows. One real tooth tap sounds exactly on every bite, a softer one between.
- On snowball: `C:\Users\PC\Developer\video-generation\film\captions\chatter.py` (picture, and the times of all bites for the sound). Teeth sound: [Freesound 509875](https://freesound.org/s/509875/), CC0.

## Arctic wind and snow
Sayuri wants to use this again.; an example is seconds 7 to 12 of that film. Laid over the finished picture, under any flat captions, so it needs no new 3D render.
- **Direction:** from top right to bottom left. Wind pushes 590 px a second left and 330 down, plus 300 px a second of falling, at the depth of the subject.
- **Real depth:** flakes fill the space evenly, from far away to 6.5 times closer than the subject. So there are many small sharp ones and a few big, blurred, fast ones close to the lens.
- **Gusts, not a steady stream:** three uneven ones, at 0.55, 2.05 and 3.45 s, with lulls between. Strong wind blows flatter, lulls fall steeper. Flakes come in patches and veils.
- **Start and end:** almost empty, thick after 0.7 s, thinning over the last second.
- **Colour:** cold pale blue (217, 227, 241), never pure white. Every flake tumbles and glints a little, with soft motion blur.
- **With the shiver:** near flakes move up to 4 times as much as the picture.
- **Sound:** three winds together ([670682](https://freesound.org/s/670682/), [117136](https://freesound.org/s/117136/), [369423](https://freesound.org/s/369423/), all CC0) that swell exactly with the gusts, and a few ice cracks.
- **Words behind the snow need a strong colour.** Pale silver-blue got lost, royal blue reads.
- On snowball: `C:\Users\PC\Developer\video-generation\film\snow\` (`README.md` has the commands; amount, wind and colour are settings at the top of `snow.py`).
