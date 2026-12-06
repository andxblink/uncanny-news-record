# VIPBench: listeners often hear a voice clone as a different person

A Northwestern benchmark of 124,876 listener judgments finds that voice clones split listeners and that speaker models only partly match human hearing.

When listeners heard a real recording of a person next to an AI voice clone of that same person, they said the two were different people in 41 percent of their answers. A voice clone is synthetic speech made to sound like a specific person from a sample of their real voice. The figure comes from VIPBench, a test set of how people hear voice identity, built by Xudong Tang and Matthew Groh of Northwestern University. Their [paper](https://arxiv.org/pdf/2611.05638v1) was posted to the [arXiv](https://arxiv.org/abs/2611.05638v1) research archive on 3 November 2026 for the NeurIPS 2026 AI conference. The data was first released on 6 May 2026 and expanded on 30 September, according to its [changelog](https://huggingface.co/datasets/sendfuze/vipbench/blob/main/CHANGELOG.md).

## What listeners did

The team recruited 1,290 English-speaking listeners through Centaur AI, an online platform that recruits and pays study participants. Of the 1,258 who filled in a questionnaire, two thirds were women and most were 18 to 34. In each trial a listener heard one recording, a short beep, then a second recording, and answered whether the same person spoke in both. They gave 124,876 answers on 9,800 pairs.

The voices belong to 100 public figures who speak American English, balanced across men and women, two age brackets and five dialect groups, such as Southern American and New York City English. Real recordings came from interviews and podcasts on YouTube. Clones and voice blends, which mix two people's voices, were made with Cartesia Sonic 3, commercial software that turns text into speech. The authors say cloning public figures' voices was approved by an institutional review board, the ethics committee for research with people, and listeners gave consent.

Listeners did not always agree on real voices either. Given two different real recordings of the same person, they answered "different" 31 percent of the time. For a real recording and a clone of that person, it was 41 percent. Counted by pair, the majority judged the clone to be someone else on 26 percent of the 400 clone pairs, and the vote was tied on another 16 percent.

The authors argue this matters for voice login systems. A bank system trained only on who actually produced each recording would likely accept clones as the customer, they write. The study itself measured listener answers and model scores, not login decisions.

## How models compared

The team tested eleven public speaker-recognition models, software that turns a voice into numbers so two recordings can be compared, on how well their similarity scores predicted the share of listeners who answered "same". Because listeners disagree among themselves, no model can predict them perfectly. The authors estimate that limit and call it the noise ceiling. No model reached it. The best, resemblyzer, a model distributed as a Python package, got 61 percent of the way. It also agreed with the listener majority more often than 72 percent of the 806 listeners who judged at least 10 pairs.

Models trained on labels saying who spoke matched listeners better than models that learned from unlabelled speech. Yet within the labelled group, accuracy at naming the speaker did not decide which model best matched human ears. On pairs of real recordings, resemblyzer got about 12 percent of same-or-different calls wrong at its balanced setting, where false matches and false rejections are equally common. Four other models got below 2 percent wrong, and none of them matched listeners better than resemblyzer.

## Limits

All voices are public figures, so the study cannot say whether listeners treat private people's voices the same way. Every clone and blend in the main set came from one commercial system, and a smaller check with a second system was too small to settle whether one of the key results depends on that system. The authors note that knowing which clones listeners accept could help someone make fraudulent calls more convincing, and they publish no guidance on making clones more convincing. The paper acknowledges funding and support from VeryAI and states no competing interests.

## Sources

- [arXiv: VIPBench: A Human-Aligned Benchmark for Voice Identity Perception in the Age of Voice Cloning](https://arxiv.org/abs/2611.05638v1), 3 November 2026
- [Tang, Groh: VIPBench (PDF)](https://arxiv.org/pdf/2611.05638v1), 3 November 2026
- [Hugging Face: VIPBench changelog](https://huggingface.co/datasets/sendfuze/vipbench/blob/main/CHANGELOG.md), v1.0 6 May 2026, v1.2 3 November 2026

*This post was written with AI. Every claim was checked against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
