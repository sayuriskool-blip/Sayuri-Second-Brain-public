# FFmpeg commands that worked

A few short commands, so nobody has to work them out again. All were run on snowball with FFmpeg 9.0.2, Dec 30, 2026, 12:16 to 12:24 pm, on a made-up 1080 × 1920 test clip with a computer voice. Not yet on a real phone clip: try 10 seconds first. Work on a copy.

## Look at a file
`ffprobe -v error -select_streams v -show_entries stream=width,height,r_frame_rate,avg_frame_rate,color_transfer -of default=nw=1 IN.mov`
- `arib-std-b67` or `smpte2084` means HDR; `bt709` is normal.
- Two different frame rates mean an uneven one.

## Uneven frame rate to a steady 30
`ffmpeg -i IN.mp4 -vf fps=30 -fps_mode cfr -c:v libx264 -crf 17 -c:a copy OUT.mp4`
6 seconds with 117 uneven frames became 180 even ones, in 6.6 seconds.

## HDR to normal colours
`ffmpeg -i IN.mov -vf "zscale=t=linear:npl=203,format=gbrpf32le,zscale=p=bt709,tonemap=mobius:desat=0,zscale=t=bt709:m=bt709:r=tv,format=yuv420p" -c:v libx264 -crf 17 -c:a copy OUT.mp4`
- We turned a normal clip into HDR (HLG, the kind iPhones record), brought it back, and compared with the original. Higher is closer: this one 20.7 dB, `hable` with `npl=100` 18.0, the `libplacebo` filter 17.8, no conversion at all 16.0 and visibly washed out.
- Too dark or too bright on your clip? Try the `hable` version. No setting fits every clip.

## Noise in the picture
`ffmpeg -i IN.mp4 -vf "nlmeans=s=4:p=5:r=9" -c:v libx264 -crf 17 -c:a copy OUT.mp4`
Clearly cleaner (26.3 to 29.8 dB against the clean original), but slow: about half a second a frame at full size. The fast filter `hqdn3d` hardly helped (26.5).

## Hiss and hum behind a voice
`ffmpeg -i IN.mp4 -c:v copy -af "highpass=f=80,afftdn=nr=12:nf=-50:tn=1" OUT.mp4`
The background fell by about 7 dB, from -43 to -50. We measured it; nobody has listened yet. Too much of it makes voices sound watery.

## Loudness for social media (-14)
A compressor, a volume step and a limiter:
1. `ffmpeg -i IN.wav -af "acompressor=threshold=-24dB:ratio=4:attack=5:release=80" A.wav`
2. Measure: `ffmpeg -i A.wav -af ebur128 -f null -` and read the last `I:` value, for example -29.1.
3. Add the difference and catch the peaks: `ffmpeg -i A.wav -af "volume=15.1dB,alimiter=limit=0.84:level=false" -ar 48000 OUT.wav`

**Compared with the established tool** [ffmpeg-normalize](https://github.com/slhck/ffmpeg-normalize) 1.47.10 on five of our sound files, Dec 31, 2026. All five had peaks at or under -1.0:

| File | ffmpeg-normalize | These three steps |
|---|---|---|
| 1, already at -14.0 | -14.0 | -14.0 |
| 2 | -19.8 | -14.5 |
| 3 | -19.1 | -15.2 |
| 4 | -18.9 | -14.2 |
| 5 | -16.1 | -13.9 |

It stays too quiet when a sound has sharp peaks. Its strength is leaving the sound more as it was, so try it first on plain speech or music. Nobody has compared the two by ear. Measure again at the end.

## Captions
1. Speech to words with times: Whisper (`faster-whisper`, model `small.en`) needed 4.3 seconds for 10.7 seconds of speech on the processor. Save short lines as an SRT file. If it stops with an error while opening the sound file, let FFmpeg decode the sound first and hand that over.
2. Into the picture: `ffmpeg -i IN.mp4 -vf "subtitles=CAP.srt:force_style='FontName=Arial,Bold=1,FontSize=13,Outline=1.5,Shadow=0,Alignment=2,MarginL=43,MarginR=107,MarginV=105'" -c:v libx264 -crf 17 -c:a copy OUT.mp4`

At 1080 × 1920 this gives a line about 87 px high, two lines at most for up to 21 characters, inside the [box](formats-and-safe-areas.md#vertical-safe-areas). The numbers in the style are not pixels: the filter counts a picture 288 high.

## Checking without watching
- **One picture per second on a sheet:** `ffmpeg -i IN.mp4 -vf "fps=1,scale=270:-1,tile=5x2" -frames:v 1 SHEET.png`
- **How Instagram's profile grid cuts the first frame:** `ffmpeg -i IN.mp4 -frames:v 1 -vf "crop=1080:1440:0:240" GRID.png`
- **Does it [loop](kinds/shorts.md#loops)?** `ffmpeg -i IN.mp4 -sseof -0.1 -i IN.mp4 -lavfi "[0:v]trim=end_frame=1,setpts=PTS-STARTPTS[a];[1:v]reverse,trim=end_frame=1,setpts=PTS-STARTPTS[b];[a][b]ssim" -f null -` compares the first and the last frame; 1.0 means the same.
