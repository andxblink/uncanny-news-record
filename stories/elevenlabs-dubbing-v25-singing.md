# ElevenLabs says its Dubbing v2.5 model can translate songs as well as speech

ElevenLabs launched Dubbing v2.5, which it says keeps a speaker's voice in 90+ languages and can dub sung vocals. Its gains are self-reported.

ElevenLabs, a company that makes AI voice and audio tools, launched Eleven Dubbing v2.5 on 15 December 2026. Dubbing means replacing the speech in a video or recording with speech in another language. The new model is meant to keep the original speaker's voice and delivery in the translation, and, in the words of the [launch post](https://elevenlabs.io/blog/eleven-dubbing-v2-5), it is "as far as we know, the first dubbing model that can sing." The post gives no comparison with other systems to back that claim.

## Songs in the same file

According to the post, music-led parts of a video were often handled separately or left in the original language. With v2.5, a user uploads the full mix, the finished soundtrack with voices, music and effects together, and gets back a full mix with translated vocals. The company says no stem separation is needed, meaning the voice does not first have to be split off from the other tracks. It says the model keeps rhythm and pitch so that dubbed singing stays in time and in tune with the music, across genres including pop, hip hop, rock, country and R&B, and that the instrumental tracks stay unchanged.

The post also says dubbed voices now take on the accent of the target language. A speaker dubbed into Spanish should sound like a native Spanish speaker while remaining "unmistakably the original person." ElevenLabs calls the carry-over of the original accent "source accent leakage."

## Self-reported improvements

ElevenLabs compares v2.5 with its previous model, Dubbing v2, using what it calls "internal evaluations." It reports that the word error rate, a measure of how far the dubbed speech departs from the translated script, falls by 60%. Segments left undubbed in the source language fall by 64%, duplicated voiceover by 96% and source accent leakage by 51%. The post does not say what material, languages or scoring method were used, and the results have not been published for others to check. They are the company's own figures, not independent tests.

The post names Vimeo, monday.com and eToro as launch partners that gave feedback during development. It quotes Alessandro Pedrani, AI lead at Vimeo, saying the model "stays perfectly in tune during songs."

## Voice likeness and labels

The post says v2.5 keeps the speaker recognizable across more than 90 languages. It does this with a copy of the original voice: Pedrani speaks of "dubbing with voice cloning", and the post lists a cloning-strength control. The company's [dubbing documentation](https://elevenlabs.io/docs/overview/capabilities/dubbing), which on launch day still described Dubbing v2, explains a "cloning strength" setting on a scale of 0 to 10. Higher values make the dub sound more like the original speaker but can carry over more of the original accent. The same page says free-tier dubs from Dubbing v2 are watermarked automatically and paid-tier dubs are not. The launch post does not mention watermarks or consent for v2.5.

ElevenLabs says v2.5 is available in its ElevenCreative, ElevenAPI and ElevenMusic products. Enterprise customers of its API get transcript editing, audio regeneration, cloning-strength control and handling of several speakers.

## Sources

- [ElevenLabs: The world's first dubbing model that can sing](https://elevenlabs.io/blog/eleven-dubbing-v2-5), 15 December 2026
- [ElevenLabs Documentation: Dubbing](https://elevenlabs.io/docs/overview/capabilities/dubbing), accessed 15 December 2026

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
