# VisualTalk-Bench tests whether avatar presenters point at what they talk about

A new preprint benchmark finds AI avatar presenters can get facts right and look polished while pointing at the wrong part of a chart.

An AI avatar can state a correct number, show an accurate chart and still point at the wrong bar. A preprint posted on 19 November 2026 introduces [VisualTalk-Bench](https://arxiv.org/abs/2611.25444v1), a benchmark built to catch that kind of error in avatar-led explainer videos. Its authors, from the University of Science and Technology of China, Leadde AI and Tsinghua University, report that the systems they tested often failed to point accurately, even when their facts and image quality scored well. The paper is posted on arXiv as a preprint.

## What the benchmark measures

The task is a video that answers one user question through a presenter avatar: either a question about a supplied financial report, or a Chinese or English educational question with no source document. According to the [paper](https://arxiv.org/pdf/2611.25444v1), the benchmark includes 800 manually screened reference videos and a separate set of 100 evaluation requests.

It scores five dimensions: content factuality, speech and visual consistency, visual quality, motion smoothness and what the authors call avatar and content pointing. For pointing, an evaluator first works out which element on screen the narration refers to, then checks the gesture at that moment. The authors argue that existing benchmarks rarely test this link.

## What the tests found

The team compared six complete agent setups on the same 100 requests and 140 scenes: their own modular system, Avatar-O Agent, and agents built on MiniMax, Seedance, HeyGen, LiveAct and Vidu models.

Factual precision was high. Speech factual precision ranged from 96.12 to 99.30 on a 0 to 100 scale, although the paper notes that this measure does not count information a system left out. Pointing was weaker. The agents built on HeyGen, LiveAct and Vidu produced no assessable directed pointing gestures, and the authors note that these agents do not implement content-aware pointing. The HeyGen-backed agent still had the highest visual quality score, 84.75.

Pointing rate and pointing accuracy are both scored from 0 to 100. The Seedance-backed agent scored 82.74 on pointing rate but 21.15 on accuracy. The MiniMax-backed agent scored 4.63 on accuracy. Avatar-O Agent scored 95.39 on pointing rate, yet 49.85 on accuracy. The authors describe this as evidence that planned targets do not guarantee accurate execution, and they say small margins between systems are not reliable without uncertainty estimates.

## What viewers said

In a study with 26 participants rating four of the agents, Avatar-O Agent had the highest mean scores on visual guidance, perceived pointing accuracy and explanation effectiveness. It was preferred in 76 of 181 judgeable responses, or 42.0 percent. The HeyGen-backed agent ranked second on explanation effectiveness despite low guidance and pointing ratings, which suggests viewers can find a video helpful without precise gestures.

The authors flag the limits themselves. The pool was small, 18 of the 26 participants gave partial responses, and no significance tests were run. The study does not show any effect on learning. The best-scoring system is the authors' own, and three of the six authors list Leadde AI as their affiliation.

## Why it matters

The benchmark separates two judgments a viewer makes at once: whether the content is right, and whether the presenter is actually connected to it. Among the six configurations tested, the systems did much better at the first. The authors say they will release the data and code.

## Sources

- [arXiv: VisualTalk-Bench: Evaluating Question-Driven Avatar-Led Video Explanations](https://arxiv.org/abs/2611.25444v1), 19 November 2026
- [Zhang, Xu, Chen, Zhang, Yang, Li: VisualTalk-Bench (PDF)](https://arxiv.org/pdf/2611.25444v1), 19 November 2026

*This post was written with AI. Every claim was checked against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
