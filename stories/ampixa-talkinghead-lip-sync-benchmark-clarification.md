# Ampixa separates two builds in the lip-sync scores for its portrait animator

Ampixa's updated model card reports lip-sync scores for two builds of its talking-head tool against Ditto, measured on different test sets.

Ampixa has revised the model card for talkinghead, its tool that animates a portrait from an image and a speech track, to spell out which build its lip-sync numbers describe. A [model-card change dated 27 November 2026 at 07:04 UTC](https://huggingface.co/ampixa/talkinghead/commits/main) is labelled as a refinement of the lip-sync claims and adds end-to-end timing on an Nvidia laptop. The weights themselves were uploaded the evening before, at 19:08 UTC on 26 November.

## Two builds, two test sets

The [model card](https://huggingface.co/ampixa/talkinghead) separates results for an earlier full-quality build from results for the real-time renderer that ships. Both are compared with another system, Ditto, on the SyncNet LSE-C metric.

The earlier full-quality build scored 5.23, against 5.31 for Ditto, across 15 test cases in Nepali and English. A second result, 0.51 below Ditto on seven cases, used the renderer that ships, but inside an earlier pipeline with an InsightFace face crop and the original HuBERT audio features. The exact release crops faces with MediaPipe and uses its own audio encoder. For that release, Ampixa reports only checks of individual clips, not a benchmark score.

Because the two builds were measured on different sets of cases, the two gaps cannot be compared to show how much quality the real-time renderer gives up, and neither figure is a benchmark of the exact release. Each figure only describes its own set.

## Local renderer versus browser demo

Ampixa also distinguishes between a native renderer that runs locally and a demo in the browser. The team states plainly that the browser version is not real-time: on an M4 Pro it takes about 245 ms per frame. The [project's code is on GitHub](https://github.com/Ampixa/talkinghead).

## Limits of the evidence

All figures come from Ampixa. The card names hardware only for its timings, among them the Nvidia RTX 3050 Ti laptop and the M4 Pro discussed here. It does not say which machine produced each lip-sync score. No independent timing and no viewer study are reported. LSE-C is an automated lip-sync score, not a measure of whether a face looks natural to the people watching it.

## Sources

- [Ampixa on Hugging Face: talkinghead model card](https://huggingface.co/ampixa/talkinghead), 27 November 2026
- [Ampixa on Hugging Face: change history of the talkinghead repository](https://huggingface.co/ampixa/talkinghead/commits/main), 26 and 27 November 2026
- [Ampixa on GitHub: talkinghead code](https://github.com/Ampixa/talkinghead)

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
