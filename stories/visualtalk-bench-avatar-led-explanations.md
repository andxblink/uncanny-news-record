# VisualTalk-Bench tests whether avatar presenters point at what they talk about

A preprint benchmark finds AI avatar presenters can get facts right and look polished while pointing at the wrong part of a chart.

An AI avatar, a computer-generated presenter, can state a correct number, show an accurate chart and still point at the wrong bar. A paper posted on 19 November 2026 introduces [VisualTalk-Bench](https://arxiv.org/abs/2611.25444v1), a benchmark (a fixed set of test tasks with scoring rules) built to catch that kind of error in explainer videos led by avatars. Its authors, from the University of Science and Technology of China, Leadde AI and Tsinghua University, report that the systems they tested often pointed badly or not at all, even when facts and image quality scored well. The paper is a preprint on arXiv, an open archive where research is shared before peer review.

## What the benchmark measures

Each task asks a system for a short video in which an avatar answers one question. Some questions are about a supplied company financial report. Others are school-style questions in Chinese or English with no source document. According to the [paper](https://arxiv.org/pdf/2611.25444v1), the benchmark includes 800 reference videos screened by two human reviewers and a separate set of 100 test questions.

It scores five things: whether the facts are right, whether the narration matches what is on screen at that moment, image quality, how smoothly the presenter moves, and pointing. For pointing, an evaluator first works out which item on screen the narration refers to, then checks where the avatar's hand or arm is aimed at that moment.

## What the tests found

The team compared six complete systems, which the paper calls agents, on the same 100 questions and 140 scenes. One was the authors' own system, Avatar-O Agent. The other five were built around video generators from MiniMax, Seedance, HeyGen, LiveAct and Vidu.

Facts held up well. On a 0 to 100 scale, the share of checkable spoken claims judged correct ranged from 96.12 to 99.30. The checking was done by an AI language model, and the paper notes that this score does not count information a system left out.

Pointing was weaker. The agents built on HeyGen, LiveAct and Vidu made no pointing gestures that could be scored, and the authors say these agents were not set up to point at content. The HeyGen-backed agent still had the highest image quality score, 84.75.

The paper reports two pointing scores, both from 0 to 100. Pointing rate is how often the avatar gestured when the narration named an item. Pointing accuracy is how often those gestures landed on the right item, with near misses counted as half. The Seedance-backed agent scored 82.74 on rate but 21.15 on accuracy. The MiniMax-backed agent scored 4.63 on accuracy. Avatar-O Agent scored 95.39 on rate and 49.85 on accuracy. The authors say this shows that planning a target in advance does not guarantee the gesture hits it, and that small gaps between systems are not reliable without measures of uncertainty.

## What viewers said

In a study with 26 participants rating videos from four of the agents, Avatar-O Agent had the highest average ratings for visual guidance, perceived pointing accuracy and how well the video explained the answer. It was the preferred video in 76 of 181 usable responses, or 42.0 percent. The HeyGen-backed agent came second on explanation despite low ratings for guidance and pointing, which suggests viewers can find a video helpful without precise gestures.

The authors flag the limits: the group was small, 18 of the 26 participants answered only part of their questionnaire, and no statistical significance tests were run. The study does not show any effect on learning. The best-scoring system is the authors' own, and three of the six authors list Leadde AI as their affiliation.

## Why it matters

The benchmark separates two judgments a viewer makes at once: whether the content is right, and whether the presenter is actually connected to it. Among the six systems tested, the first was handled much better than the second. The authors say they will release the data and code.

## Sources

- [arXiv: VisualTalk-Bench: Evaluating Question-Driven Avatar-Led Video Explanations](https://arxiv.org/abs/2611.25444v1), 19 November 2026
- [Zhang, Xu, Chen, Zhang, Yang, Li: VisualTalk-Bench (PDF)](https://arxiv.org/pdf/2611.25444v1), 19 November 2026

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
