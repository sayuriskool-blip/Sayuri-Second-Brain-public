# AI video models

Text or a picture in, a short clip out. This changes every few months, so check the maker's page first.

- **Sora is gone:** the app ended on Apr 26, 2026 and the API on Sep 24, 2026. [OpenAI](https://help.openai.com/en/articles/20001152-what-to-know-about-the-sora-discontinuation)
- **Google:** Veo 3.1 left the Gemini API; Gemini Omni 1.2 Flash is the model for clips. [Google](https://ai.google.dev/gemini-api/docs/video)
  - 3 to 15 seconds, up to 30 by extending, up to 6 reference pictures. [Google](https://ai.google.dev/gemini-api/docs/omni)

## Wan 2.2 on snowball
[Wan 2.2](https://github.com/Wan-Video/Wan2.2) is Apache 2.0, free for business. The big image-to-video model is installed in the program WanGP. We have seen one clip from it:
- **8 seconds at 1280 × 720, no sound, took 39 minutes** (30 steps, RTX 4090).
- The product and its words stayed almost still and readable, but a drawing on the label smeared for a moment and a moving part flew off and came back. So check every frame, and lay a real label on top afterwards.

## Making a 3D video look filmed
- **Gemini Omni 1.2 Flash** (in Google Flow), one 3-second test on our own 3D room with a person: it kept the camera path, pose and layout, and made skin, hair and cloth look real. It also swapped the person's face, a hand prop and the window view, and changed the light, although the prompt said to keep everything else the same.
- **DLSS 5** is made for this: it adds realism to a rendered picture and is trained to stay true to the scene. Officially it runs inside games, on RTX 50 cards. [NVIDIA](https://research.nvidia.com/labs/adlr/DLSS5/)
- **Runway Aleph 2.0** spreads one edited frame over a clip of up to 30 seconds at 1080p, so the look can be approved as a still first. [Runway](https://runway.com/product/aleph-2)
