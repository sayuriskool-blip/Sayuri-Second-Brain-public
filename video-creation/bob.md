# Bob

[Bob](https://github.com/bndrwe/bob) is a free 3D tool (MIT licence) that builds models and renders pictures from a short script. It is good for exact products and cheap to repeat. The commands are in the shared Bob skill; read it before each Bob job. This page holds what the skill doesn't: what is useful for video, our timings and our traps.

**Version:** 1.4 on snowball since Dec 30, 2026. The other two computers keep the older one on purpose. **Start from the closest of [its own examples](https://github.com/bndrwe/bob/tree/main/examples)** instead of an empty script.

"Earlier project" means older work with Bob 1.3. Facts about what Bob can do come from its [own documents](https://github.com/bndrwe/bob/blob/main/docs/FAQ.md); the rest we saw ourselves.

## Useful for video
- **Draft mode (fast)** draws instead of tracing light. Good for layout; it leaves out motion blur, lens blur, rain and snow.
- **Preview** makes a 400-pixel picture in a fraction of a second.
- **Parts that don't move are built once** and reused in every frame.
- **Falling and bouncing objects:** up to 1,000 solid pieces.
- **Many versions in one run,** for example colours.
- **Pictures as surfaces:** logos and textures from image files, with see-through holes; reads and writes GLB models.
- **Transparent background,** to place the product over text or another scene.
- **Frames** as PNG pictures, GIF or raw video; FFmpeg makes the final file. Largest picture 8192 × 4096.
- **Its own example (the reel tool)** makes a film in shots, drafts them quickly and re-renders single shots. Copy that pattern.
- **Hand over to Blender:** an import tool rebuilds materials, cameras and lights there, for extra layers (grey, wireframe, movement, cut-outs).
- **Live viewer:** turn the model, switch on the wireframe, and save it as one web page file for a phone.

## What it can't do
- No wireframe picture in the renderer; only the live viewer shows it.
- One material per part.

## Speed
On snowball (RTX 4090), Dec 30, 2026, one product with 9 parts and 4 soft lights

| What | Time |
|---|---|
| Preview, 400 px, 8 samples | 0.23 s |
| Tall HD still (1080 × 1920), 64 samples, graphics card | 0.96 s |
| The same while moving | 0.93 s a frame |
| The same on the processor | 71.29 s (the PC was also busy with another render) |
| 4-second draft, 96 frames at 540 × 960, 16 samples | 8.2 s, plus 1.55 s to make the file |

So a 30-second ad **without motion blur** takes about 12 minutes at 24 frames a second, 14 at 30, and over 14 hours on the processor. **With motion blur on every frame it is about 45 to 70 minutes,** because each frame takes 4 to 5 times as long. Always use the graphics card version for finals. The totals are our sums, not a measured full ad.

**Motion blur**
- Bob runs the script 8 times for each blurred frame, so building the scene counts 8 times. On light scenes that made frames 4 to 5 times slower. On heavy ones, where tracing takes most of the time, 1.3 to 2.7 times (earlier project).
- **16 samples with blur leave speckle; 64 looked clean** in one still.
- So: off in previews, on only in fast shots.
- **Often faster and cleaner: average 3 to 8 sharp pictures** taken at moments in between, in linear light. 1 to 6 s a frame where Bob's own blur took about 8, and no speckle.

**What takes the time depends on the scene.** Measure your own first.

| Scene | Result |
|---|---|
| A product: 150,000 to 410,000 triangles, 1080 × 1920, 64 samples | Size and samples matter most. 63% fewer triangles: only 24% faster |
| Earlier project, small previews (540 × 960, 16 samples) with a detailed product and thousands of small objects | Nearly all the time went into building the scene (0.33 s for the product, 1 s for a million triangles); tracing took 0.03 s. There 64 samples cost little more than 16, and a light copy of the model (a third of the triangles, half-size labels) was 3 times faster |
| Earlier project, heavy finals (1080 × 1920): glass, haze, fur | Test frames of 14 to 157 s with 256 samples, up to 325 s on a busy card; fur 20 to 38 s with 40 samples. So 1 to 11 hours for 10 seconds |
| Same, a scene of clay | 128 samples looked good enough in small tests; 256 were clean. 79 s a picture |
| House in color, 540 × 960, 481 frames | The graphics card was the limit (80 to 93% busy). 362 s became 198 s: 16 samples instead of 32, and see-through parts left out while nobody can see them. Baking shapes and lighter furniture gained almost nothing |

**One Bob mostly waits for a single processor core; six at once use the card.** A scene with shapes cut and joined in the script took 1.6 s a frame at any size or sample count. Dec 30, 2026, 48 frames, 6 pieces at once, 16 samples:

| | 540 × 960 | 1080 × 1920 |
|---|---|---|
| Snowball, RTX 4090 | 13.0 s | 23.8 s |
| MacBook, M5 Pro (Metal) | 14.9 s | 46.2 s |

The laptop's Intel graphics can't be used by `bob-gpu`; on its processor it was more than 10 times slower. Bob 1.3 can't read JPG textures; 1.4 can.

**In a big scene, at 1080 × 1920:**
- **One moving part makes Bob rebuild the whole scene, even when it is out of sight:** about 600 ms a frame, against 45 ms when nothing moves. Let moving parts exist only while they are seen, or while their shadow or reflection is.
- **One see-through part nearly doubles the time of the whole picture.** Frosted letters drawn solid, with matched colours, took 2.0 to 2.2 s instead of 3.8 to 4.2 s.
- **Six pieces at once can be slower than one at full size:** 8.7 against 4.8 s a frame with see-through parts, reason unknown. Time 1, 2 and 6 on the slowest frames first. The table above is from a lighter scene.
- **Ten pieces at once were faster with nothing see-through:** about 1.3 instead of 2.1 s a frame (RTX 4090, each frame three pictures laid over each other). One at a time left the card about half idle. Dec 31, 2026.
- **A glass shell without see-through parts:** draw the shell alone as a near-black shiny surface, so only its bright edges show, and lay that picture over the inside with the "screen" blend. Dec 31, 2026.
- **Estimate from the slowest frames, not the opening.** The easy start took 1.2 s a frame, the whole film 4.3 s, so the promised 20 to 40 minutes became 58.
- **On Windows, a render started in the background may run only on the processor's slow cores.** On an i7-14700K, 12 of 28 threads were busy and all 8 fast cores sat idle. After turning off power throttling for each Bob process (`SetProcessInformation`, `ProcessPowerThrottling`), 24 frames on the graphics card took 8.5 to 9.2 s instead of 13; without it, one frame took 14 s instead of 46. Check the load of each core before trusting a speed test.
- **Set `vary=0` in `mat()` before parts come and go.** Otherwise the random tint of the other parts jumps each time.

**Don't round the edges of many joined boxes in the script** (`bevel(all, ...)` after a `join`). One such line on a metal cabinet took most of the time: 933 against about 260 ms a frame. Save the finished shape as a PLY file instead.

**Round metal parts, wires and fans need `round=0` in `mat()`,** or thin ones get saw-toothed or beaded edges.

**Don't make many tiny parts glow** (sparkles in ice). Bob treats every glowing triangle as a lamp, which cost about 150 ms a frame. An over-bright color such as `color=(5.5,5.7,5.9)` looked the same without that cost, but it needs light on it.

**`alpha` (part see-through) doubled the drawing time** of melting ice, 256 to 527 ms a frame. Coloring thin ice like the metal under it, by its thickness, looked glassy and cost nothing. Dec 31, 2026

**Water on copper must be a metal too,** just shinier than the pipe. A plain copper color looked like salmon paint.

**Keep surface pictures small and save them as uncompressed PNG.** Bob reads each picture from disk again for every frame: 43 million pixels cost about 1 s a frame. That PNG is read about 6 times faster than a JPG (5 against 31 ms).

**Shapes with picture positions: GLB or OBJ, not PLY.** Bob ignores the positions in a PLY. With them, one small color picture gives a joined shape many colors.

**Several chats building parts of one scene:** give all of them the same camera, a limit for triangles and picture size, and the exact points where parts meet. Without agreed points, two parts drew the same pipe.

**For judging motion, use `--fast` on the processor.** It draws instead of tracing light, needs no graphics card, and shows real models and textures. Product film, 360 × 640: 535 frames in 268 s with 12 pieces at once on 28 threads, while other chats used the graphics card. Reflections can look wrong. Dec 30, 2026

**One see-through part (`transmission`) slows the whole picture, even when it is out of sight** (384 against 233 ms a frame). Make none see-through or don't bother: removing it from only the big parts barely helped. A script that does this by itself, on snowball: `C:\Users\PC\Developer\video-generation\film\render\fast.py` (not for motion blur or `drop()`).

## Settings we use
- **Shape report:** every part must say it is watertight, with no warnings and the right size.
- **Lights:** about 10 W for a light half a metre from a small part, 300 W at 2 to 3 metres. Bob's skill
- **Colour view:** test it on your own label. With a brightly printed product, `aces` kept the colours best, `agx` washed them out and `none` burned out the white. For film-like character scenes `agx` plus a colour correction worked.
- **Words in 3D:** Bob's own 3D text looks like pixel blocks, and rounding text on the spot took 10.8 s for one word. Make each word once, save it as an OBJ file and load it.
- **Letter outlines overlap in some fonts** (Inter's "e", "d", "t"). Made 3D as they are, they get dark slits or holes. Join the outlines first (`unary_union` in shapely), then look at large letter crops: the shape report said watertight while letter faces were broken.
- **Black that stays black in a white room:** `ior=1.25`. Normal plastic mirrors about 4% of the room and looks grey.

## Traps
- **Always set `exposure=` when a film is drawn in pieces.** Without it Bob darkens a bright picture by itself, decided by the first frame of each run, so brightness jumped up to 9% where pieces met. `exposure=` also takes a value per frame, for one smooth line. Check with the average brightness of each frame around the joins.
- **Automatic edge rounding on parts that are already round makes spikes.** Switch it off there.
- **The browser viewer looks brighter or darker than the render.** Give it its own brightness.
- **Falling objects:** on a detailed model the fall was slow and never came to rest; with simple boxes and a dome as stand-ins it took 0.1 s and came out the same each time. All of them start falling at time zero, so record one short fall per word and play it back when needed.
- **Loaded models may report "not watertight".** For looks alone that did no harm.
- **The automatic ground sits under the lowest part,** so a hidden object far below moves the floor.
- **Three or more copies get slightly different colours.** Set the variation and wear to 0 if they must match.
- **Fog above about 0.03 washes everything out,** and a light in a scene 10 times larger needs 100 times the power.
- **Keep randomness fixed and let one time value drive everything,** or pictures jump between frames.
