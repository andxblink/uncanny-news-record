# AURA paper describes a talking-head avatar that streams video as speech arrives

The arXiv version of a Kyutai-led paper reports two models that turn live audio and one image into talking-head video, the smaller in real time.

The arXiv version of a research paper describes AURA, a pair of models that generate a talking-head video from a single reference image and a stream of speech, chunk by chunk, while the audio is still arriving. The paper, [AURA: AUdio-dRiven streaming Avatar](https://arxiv.org/abs/2611.26540v1), is by Nathaniel Cohen, Nicolas Dufour, Amélie Royer, Alasdair Newson and Patrick Pérez, with affiliations at Kyutai, ISIR at Sorbonne Université and Google DeepMind. Earlier versions with the same title and authors describe only the larger 720p model. One was made public on [OpenReview](https://openreview.net/forum?id=RhoDP829cX) on 9 August 2026 as a submission to the Generative AI for Audio-Visual Content Creation (Gen4AVC) workshop, and the workshop [programme](https://gen4avc.github.io/eccv2026/) lists it as poster 6 at the European Conference on Computer Vision (ECCV) on 8 September 2026. Another appears in the [proceedings](https://bmvc2026.bmva.org/proceedings/papers/paper_00124/) of the British Machine Vision Conference (BMVC) 2026, which [reviewed submissions](https://bmvc2026.bmva.org/dates/) before its paper decisions. That BMVC [text](https://www.bmva-archive.org.uk/bmvc/2026/assets/papers/00124.pdf) lists real-time generation on a single GPU as a remaining limitation. The version this story reports on, version 1 on arXiv, was posted on 19 November 2026 and adds the smaller model and its real-time results.

## The problem it addresses

The authors argue that current audio-driven video models produce realistic talking heads but are poorly suited to live use. According to the [paper](https://arxiv.org/pdf/2611.26540v1), models such as TalkVerse and Wan-S2V generate whole multi-second chunks at once over dozens of denoising steps, which on a single GPU takes minutes per chunk. A voice assistant or virtual avatar, they write, needs a face generated on the fly from audio of unbounded length.

AURA instead needs only the audio of the current chunk to start, and keeps a rolling memory of earlier chunks. The researchers distilled each slow "teacher" model into a student of the same size that uses four denoising steps per chunk instead of 50: TalkVerse for the 5B model and a 1.3B teacher they trained themselves for the smaller one.

## What the paper reports

The team built two sizes. On one H100 GPU, the paper reports that AURA 5B produces 720p video at 9.7 frames per second end to end, about 17 times faster than its TalkVerse teacher at 0.58. AURA 1.3B runs at 20.7 frames per second, faster than its 16 Hz playback rate, which the authors describe as real time and about 23 times faster than its own teacher. The abstract gives the smaller model's output as 576p, while the main results tables list it as 480p.

On automatic benchmarks, the authors report that AURA 5B matches or improves on its teacher on most metrics, and that both models beat every other compared system on CSIM, a measure of how closely generated faces match the reference identity. The smaller model ranked first, with 0.84 against 0.79 for AURA 5B on the Hallo3 test set. In a one-minute test, the smaller model's quality and lip sync stayed flat, though a few videos drifted in identity. The larger model's identity score fell from 0.76 to 0.69.

The authors also caution that distribution-based metrics can miss visible flaws. One baseline, Hallo3, scored best on several of them while showing exaggerated mouth motion and recurring hand artifacts. A human preference study, with 400 pairwise comparisons from 27 raters, favoured both AURA models over Hallo3 on all four axes tested. The smaller model ranked below the larger one and the teacher on visual quality, lip sync and naturalness.

## Why it matters

The paper frames a real-time talking face as the visual layer for voice assistants, synthetic presenters and game characters. It describes a live demo pairing AURA 1.3B with Kyutai's Unmute voice assistant, in which users talk with a synthetic avatar on a single GPU.

Training of the larger model relied on synthetic material. The authors generated 30,000 clips, 38.7 hours in total, by running the TalkVerse teacher on reference images from the Hallo3 dataset and text-to-speech audio. The smaller model's own teacher was trained on 31 hours of real Hallo3 video. The authors say they release the weights of both models and this dataset to support further research. The paper does not discuss safeguards against using such models to animate real people without consent.

## Sources

- [arXiv: AURA: AUdio-dRiven streaming Avatar, version 1](https://arxiv.org/abs/2611.26540v1), 19 November 2026
- [Cohen, Dufour, Royer, Newson, Pérez: AURA, arXiv version 1 (PDF)](https://arxiv.org/pdf/2611.26540v1), 19 November 2026
- [BMVC 2026: AURA: AUdio-dRiven streaming Avatar, paper 124, earlier 720p-only version](https://bmvc2026.bmva.org/proceedings/papers/paper_00124/), 2026
- [BMVA archive: AURA, BMVC 2026 paper 124 (PDF)](https://www.bmva-archive.org.uk/bmvc/2026/assets/papers/00124.pdf), 2026
- [BMVC 2026: Important dates](https://bmvc2026.bmva.org/dates/), 2026
- [OpenReview: AURA: AUdio-dRiven streaming Avatar, Gen4AVC 2026 poster, earlier 720p-only version](https://openreview.net/forum?id=RhoDP829cX), 9 August 2026
- [Gen4AVC Workshop, ECCV 2026: programme and posters](https://gen4avc.github.io/eccv2026/), 8 September 2026

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
