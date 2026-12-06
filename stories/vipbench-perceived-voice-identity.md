# VIPBench: listeners often hear a voice clone as a different person

A Northwestern benchmark of 124,876 listener judgments finds that voice clones split listeners and that speaker models only partly match human hearing.

When listeners compared an AI voice clone with a real recording of the person it was cloned from, they judged the two to be different people in 41 percent of their responses. The figure comes from VIPBench, a benchmark of how humans perceive voice identity, described in a paper by Xudong Tang and Matthew Groh of Northwestern University. It was posted to [arXiv](https://arxiv.org/abs/2611.05638v1) on 3 November 2026, and the [paper](https://arxiv.org/pdf/2611.05638v1) identifies it as part of the NeurIPS 2026 track on evaluations and datasets. The benchmark data itself was first released on 6 May 2026 and expanded on 30 September, according to its [changelog](https://huggingface.co/datasets/sendfuze/vipbench/blob/main/CHANGELOG.md).

## What the benchmark contains

Speaker-recognition benchmarks usually test whether a model recovers the label of who produced a recording. The authors argue that this says nothing about whether a person would hear two voices as the same speaker, which they say matters for intellectual property, cybersecurity and everyday life.

VIPBench contains 124,876 same-or-different judgments from 1,290 English-speaking listeners on 9,800 recording pairs. The voices belong to 100 public figures who speak American English, balanced across five dialect groups, two genders and two age brackets. Real recordings came from public interviews and podcasts. Clones and voice morphs, blends between two speakers, were made with Cartesia Sonic 3, a commercial text-to-speech system. The authors say cloning public figures' voices was approved under an institutional review board protocol, and listeners gave consent on the Centaur AI platform used for recruitment.

## What listeners did

Listeners were not perfect on real voices either. For two different real recordings of the same speaker, the average share of "same" judgments per pair was 0.69. For a clone paired with its source speaker, it was 0.59. By pair, the majority of listeners judged the clone to be someone else on 26 percent of the 400 same-speaker clone pairs, and the vote was tied on another 16 percent.

The authors argue that this matters for voice authentication. They give the example of a bank system trained only on recording labels, which they say would likely accept clones as the customer. The study itself measured listener judgments and model scores, not authentication decisions.

## How models compared

The team tested eleven public speech models on how well their similarity scores predict listener judgments. None reached the noise ceiling, the most that random variation between listeners allows. The best, resemblyzer, explained 61 percent of the explainable variance and agreed with the listener majority more often than 72 percent of individual listeners did.

Models trained on speaker labels aligned with listeners better than self-supervised models. Yet resemblyzer, with a 12 percent equal error rate on speaker labels for pairs of real recordings, matched listeners as well as four supervised models with equal error rates below 2 percent. Speaker-label accuracy and agreement with listeners ranked the three model types in the same order, but within the supervised group the rankings diverged.

## Limits

All voices are public figures, so the study cannot say whether listeners treat private individuals' voices the same way. Every clone and morph in the main set came from one commercial system, and a smaller check with a second system was too small to settle whether one of its key results is specific to that system. The authors note that knowing which clones listeners accept could help someone make fraudulent calls more convincing, and say they release the benchmark without guidance on making more convincing clones. The paper acknowledges funding and support from VeryAI and states no competing interests.

## Sources

- [arXiv: VIPBench: A Human-Aligned Benchmark for Voice Identity Perception in the Age of Voice Cloning](https://arxiv.org/abs/2611.05638v1), 3 November 2026
- [Tang, Groh: VIPBench (PDF)](https://arxiv.org/pdf/2611.05638v1), 3 November 2026
- [Hugging Face: VIPBench changelog](https://huggingface.co/datasets/sendfuze/vipbench/blob/main/CHANGELOG.md), v1.0 6 May 2026, v1.2 3 November 2026

*This post was written with AI. Every claim was checked against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
