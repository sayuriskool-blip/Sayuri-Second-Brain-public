# Ready-made tools first

Use what others have already perfected before writing a script. Licences and activity checked on GitHub, Dec 31, 2026. "Used" means we made something with it. Sayuri approves all spending and installs.

| Job | Use | State |
|---|---|---|
| Moving words, captions, titles, effects on footage, flat animation | [HyperFrames](https://github.com/heygen-com/hyperframes) (Apache 2.0, 117,000 stars). Its [own skills for agents](https://github.com/heygen-com/hyperframes/tree/main/skills) and [208 ready-made effects](https://hyperframes.studio/effects): look there before drawing an effect yourself | Used, 26 finished videos; on snowball. Its skills and effects: not tried yet |
| The same, simple scenes, faster | [AndrewFrames](https://github.com/Bndrwe/andrewframes) (Apache 2.0). No still pictures. One test scene took 2.3 s, HyperFrames 12.6 s | Tried, on snowball |
| 3D models and pictures | [Bob](https://github.com/bndrwe/bob) (MIT), with its [40 or so example scenes](https://github.com/bndrwe/bob/tree/main/examples), such as `studio_product`, `animation` and `character`. Start from the closest one. Our notes: [bob.md](bob.md) | Used, on snowball |
| Realistic, worn 3D machines | [Blender](https://www.blender.org/) (GPL), Cycles renderer. Faster and better looking than Bob in [our test](rendering.md#while-it-runs) | Used, on snowball and the MacBook |
| Everyday 3D objects | [Poly Haven](https://polyhaven.com/license), free for any use (CC0) | Used |
| Voices | ElevenLabs, see [the ranking](voice-and-sound.md#computer-voices) | Not tried yet |
| Speech to words with times | Whisper, through faster-whisper. [WhisperX](https://github.com/m-bain/whisperX) (BSD) adds exact times for each word | faster-whisper used, on snowball; WhisperX not tried |
| Finding cuts in a video | [PySceneDetect](https://github.com/Breakthrough/PySceneDetect) (BSD) | Not tried |
| Measuring a reference video and scoring a copy | [video-replicate-kit](https://github.com/mavrin-xv/video-replicate-kit) (MIT, 0 stars). Its shot, colour and loudness numbers helped. Its picture score stays low for a rebuilt 3D scene: 0.42 of the needed 0.80 with the same shots and colours | Used once, on snowball |
| Cutting silence out of footage | [auto-editor](https://github.com/WyattBlue/auto-editor) (public domain) | Not tried |
| Joining, repairing, export | FFmpeg, [commands that worked](ffmpeg-commands.md) | Used, on snowball |
| Sound effects | [Freesound](https://freesound.org/help/faq/), CC0 sounds only | Used |
| AI clips on our own PC | Wan 2.2, see [AI video models](ai-video-models.md) | One clip, on snowball |
| Finding a skill for another kind of video | [awesome-claude-video-skills](https://github.com/zhuyansen/awesome-claude-video-skills), a list by type with a safety grade for each | Not tried. Read a skill and its licence before installing it |

Prices change, so none are kept here: look at the tool's own page on the day.
