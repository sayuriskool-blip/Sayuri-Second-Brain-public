# Rendering and export

## Before the full render
- **Stills first,** then a small moving draft, then full size.
- **Estimate from the slowest frames, not the opening.** An easy start took 1.2 s a frame, the whole film 4.3 s, so the promised 20 to 40 minutes became 58.
- **Measure where the time goes before optimising.** At full size it was picture size and samples; in small previews it was building the scene. Numbers: [Bob](bob.md#speed).

## While it runs
- **Use the graphics card:** about 1 second a frame against 71 on the processor.
- **If it stalls, check graphics memory.** A loaded local AI model held 22 of our 24 GB. Ask Sayuri before unloading it.
- **Many frames of hard, shiny objects: three.js in hidden Chrome, not a path tracer.** 1,440 frames at 1080x1920 took 28 s on the RTX 4090, each blended from 24 sub-pictures for motion and lens blur. Bob takes about 1 second a frame (above), so about 24 minutes. [three.js](https://github.com/mrdoob/three.js) (MIT)
- **Worn, realistic metal with sparks: Blender Cycles, not Bob.** The same textured machine shot, 1080x1920 with lens and motion blur on the RTX 4090, Jan 1, 2027: Cycles at 64 samples 1.6 s a frame, Blender's faster EEVEE 0.9 s (its sparks light almost nothing around them), three.js 0.2 s (reflections go through walls), Bob about 8.6 s and blotchy, because on the graphics card it can't use baked textures. One shot, judged on still frames; smoke and breaking pieces were not in the test.
- **Blender Cycles, twice as fast on the RTX 4090** (Jan 1, 2027, 1080x1920, no difference seen at real size): turn on denoising on the graphics card (off by default, saves seconds a picture); let soft see-through dust cards be seen by the camera only, without shadow, diffuse and glossy visibility (31% off a dusty film); run two Blenders side by side (24 pictures in 39 s instead of 61). A lower size enlarged afterwards, or a bigger size with fewer samples, was not better.
- **Save separate pictures, not one video file,** so a stopped render can go on. [Blender manual](https://docs.blender.org/manual/en/latest/render/output/animation.html)
- **Run it in the background, in pieces, with a log,** and delete the big raw files afterwards.

## Export
- **H.264 at CRF 17 or 18 looks lossless; 23 is the default.** [FFmpeg](https://trac.ffmpeg.org/wiki/Encode/H.264)
- **YouTube's upload settings:** MP4, H.264, progressive, AAC, index at the front ("fast start"), the frame rate you recorded in. 8 Mbps for 1080p, 12 at 60 frames, 35 to 45 for 4K. [YouTube](https://support.google.com/youtube/answer/1722171)
- Sizes and limits per platform: [formats](formats-and-safe-areas.md).
