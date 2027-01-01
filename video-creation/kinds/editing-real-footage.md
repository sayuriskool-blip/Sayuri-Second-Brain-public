# Real footage

- **Phone and screen recordings may have an uneven frame rate,** and then sound drifts away. Make a steady copy: HandBrake's "Constant Framerate" [HandBrake](https://handbrake.fr/docs/en/latest/technical/frame-rates.html) or our [command](../ffmpeg-commands.md#uneven-frame-rate-to-a-steady-30).
- **iPhones film in HDR on many models,** and may drop to 24 frames in the dark. Both can be turned off in Settings, Camera, Record Video. [Apple](https://support.apple.com/guide/iphone/change-video-recording-settings-iphc1827d32f/ios) Already filmed: [convert it](../ffmpeg-commands.md#hdr-to-normal-colours).
- **Check a downloaded driving clip for hidden cuts.** In 4 of 10 clips the usual ffmpeg scene test (0.25) missed cuts, because road and car look alike on both sides. Compare each frame with the next in the road area, flag jumps far above the 24 frames around them, then look at the frames on both sides: bridges and shadows also flag. Dec 31, 2026, 12:52 am

## Sticking graphics to a moving road
On one driving clip, Dec 31, 2026, 12:46 am; the finished video is not done yet
- **Look for repeated frames first.** 84 of 505 frames were exact copies, and the speed came out wrong until they were left out.
- **Compressed video makes smooth asphalt stick to the screen,** so general motion tracking reads almost no speed. Match the painted dashes in a flattened top-down view instead.
- **Join all frames into one road map seen from above.** Sharp, evenly spaced dashes mean the tracking is right. It showed a swallowed lane change that a middle error of 0.4 pixels had hidden.
- **Measure the camera's turn from the scenery separately, and hold the road tracking to it.** The swallowed lane change came from a false 9 degree tilt between two frames; the scenery showed at most 0.5. on short stretches, Dec 31, 2026.
- **Painted dashes are a ruler for an unknown lens.** US dashes often repeat every 12.19 m (40 ft). Starting from 420 and from 1000, the lens came out at 582 and 565. on one stretch, Dec 31, 2026.
- **Check the training data too, not only the model's licence.** RAFT and RF-DETR are free to use, but learned from data limited to research. Clean replacements with links: `Developer/video-generation/car-swerve/src/README.md`, Licences.
