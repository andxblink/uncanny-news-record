# ElevenLabs releases Voice Design v4, which builds voices from text descriptions

ElevenLabs says its new model makes invented voices with more specific accents. Its own listening test does not say who the raters were.

The voice company ElevenLabs has released [Voice Design v4](https://elevenlabs.io/blog/voice-design-v4), a model that turns a written description of a voice, such as "a young woman in her 20s with a strong Scouse accent", into a synthetic voice that belongs to no recorded speaker. The company announced it in a blog post dated 16 December 2026. It says the voices are built for Eleven v4, its newest text-to-speech model, the system that reads text aloud.

## What the company says changed

ElevenLabs says that, compared with Voice Design v3, the new model sounds more natural and captures regional accents "with greater nuance". Its examples go beyond a broad label such as "British" to a Yorkshire or Scouse accent, and to Lebanese and Egyptian Arabic. The company says requested traits such as "a quiet whisper, a subtle lisp, or a touch of gravel" stay the same when the voice reads a new line, so a made-up character keeps sounding like one person. Users can also "remix" an existing voice, for example by changing its accent or age. ElevenLabs says a "studio quality" remix removes background noise.

These are the company's descriptions. Its [Voice Design documentation](https://elevenlabs.io/docs/eleven-creative/voices/voice-design) still calls the feature "experimental" and says Professional Voice Clones, voices trained on recordings of a real speaker, "offer the highest quality and consistency".

## Where it is available

The post says Voice Design v4 "is available now" in the Voice Creation tab of ElevenCreative, the company's app, and through its API, the interface developers use. The company's [14 December changelog](https://elevenlabs.io/docs/changelog/2026/12/14) already lists Voice Design v4 as "the default model when designing and remixing voices in the app" and in its Flows tool. The [API reference for designing a voice](https://elevenlabs.io/docs/api-reference/text-to-voice/design), as read on 16 December, still listed only two model IDs, `eleven_multilingual_ttv_v2` and `eleven_ttv_v3`, and named no v4 option.

The same changelog says the company's voice agents can now check whether a caller's voice is "synthetic or human".

## The listening test

ElevenLabs reports a blind test run by its own team. Listeners heard the same passage from Voice Design v4 and from one other model, without knowing which was which, and chose which (if either) was better. The rivals were Voice Design v3, a model from Inworld and Qwen3-TTS 1.7B. The post's text calls the Inworld model "Inworld Voice Design"; its results figure calls it "Inworld TTS 2". Raters judged fluency and naturalness on every sample, and accent, vocal quality, delivery or role where they applied. The test covered 2,646 tasks with two ratings each, in seven languages. Ties, about 15% of ratings, counted as half a win.

The figure gives one share per language and rival. In English, raters preferred v4 in 70.1% of ratings against v3, 60.9% against Inworld and 77.6% against Qwen. Against v3, the share ranged from 59.1% in Spanish to 84.3% in Mandarin Chinese. The post's text explains the table with "a 77% naturalness score against v3", but the figure shows no separate naturalness scores and no 77% value against v3.

The post does not say who the raters were, how many there were, how they were recruited, how many tasks each language had, or how the voice descriptions were chosen, and it gives no margins of error. The results show which clip listeners preferred in a company test. They do not show whether listeners could tell the voices from human speech.

## Sources

- [ElevenLabs: Introducing Voice Design v4](https://elevenlabs.io/blog/voice-design-v4), 16 December 2026
- [ElevenLabs Documentation: Changelog, December 14, 2026](https://elevenlabs.io/docs/changelog/2026/12/14), 14 December 2026
- [ElevenLabs Documentation: Voice Design](https://elevenlabs.io/docs/eleven-creative/voices/voice-design), read 16 December 2026
- [ElevenLabs Documentation: Design a voice](https://elevenlabs.io/docs/api-reference/text-to-voice/design), read 16 December 2026

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
