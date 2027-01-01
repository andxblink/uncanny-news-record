# Viewers preferred Baram to two commercial avatar services in a muted video test

Baram’s developers compared four avatar systems with the sound off and found no clear overall preference when viewers saw Baram alongside LongCat.

Viewers watching pairs of muted videos preferred talking avatars made by Baram to those from two commercial services, according to [a study by Baram’s developers at Neosapience](https://arxiv.org/html/2612.46015v1). Against a third system, LongCat-Video-Avatar 1.5, the same test gave no clear winner overall.

Baram turns a still picture, a speech track and written instructions into a video of a character speaking and moving. In [Figure 20 of the report](https://arxiv.org/html/2612.46015v1), an avatar with folded arms sprouted a third arm to wave. LongCat freed one of the folded arms. The authors chose this example to illustrate the fault. It gives no indication of how often that happened.

The team [submitted the preprint to arXiv on 29 December 2026](https://arxiv.org/abs/2612.46015). All six authors list Neosapience as their affiliation. [Seongtae Kim](https://arxiv.org/html/2612.46015v1), who trained Baram’s base model, also designed and ran the evaluation, including the viewer study.

## What viewers could judge

The researchers recruited 52 English-speaking adults through Prolific. Each compared [12 study pairs](https://arxiv.org/html/2612.46015v1). The first 8.8 seconds of each video played on a loop, side by side, with the original picture between them. Viewers could see the movement instruction. The researchers hid the systems’ names and randomised which clip appeared on the left.

Viewers picked the better video overall and answered separate questions about picture quality, how closely the character and clothing matched the picture, and which clip showed more movement. They also flagged faults such as distorted hands. They heard no voices. The team [used software to check how well lips matched speech](https://arxiv.org/html/2612.46015v1).

Under [rules set in advance](https://arxiv.org/html/2612.46015v1), the team excluded 10 people who failed checks involving deliberately degraded video or a visible hand defect. Eight more triggered at least two other warnings, such as repeatedly answering very quickly or choosing the same side unusually often. That left 34 viewers and 408 judgments per question, covering 252 of the 312 distinct pairs.

## How a tie counted

A win earned one point and a “Similar” answer earned each system half a point. An even split would give each side 50%. On the question of which video was better overall, [Baram scored 69.1%](https://arxiv.org/html/2612.46015v1) of the available points across all three opponents.

In [direct comparisons](https://arxiv.org/html/2612.46015v1), Baram scored 70.6% against Company A and 89.0% against Company B. To estimate uncertainty, the researchers repeatedly drew new samples from the viewers’ responses, keeping each person’s answers together. The 95% confidence intervals were 61.0% to 79.4% against A and 80.9% to 95.6% against B.

Against [LongCat](https://arxiv.org/html/2612.46015v1), Baram scored 47.8%. The interval ran from 35.3% to 60.3%, leaving room for a preference in either direction. The result cannot establish that the systems were equally good.

The [breakdown in Table 27](https://arxiv.org/html/2612.46015v1) shows why the exclusions matter. On 26 cases featuring animated animals or stylised human portraits, Baram scored 33.3% against LongCat, with an interval of 19.0% to 48.3%. Counting the eight viewers with multiple warnings brought that score to 42.9%. The interval then spanned 29.5% to 56.0%, making LongCat’s advantage less certain.

## Limits of the comparison

The [viewer study covered 52 of 282 cases](https://arxiv.org/html/2612.46015v1). The team had already used the 26 original portraits behind the human characters to help choose which version of Baram to develop further.

The [commercial comparisons](https://arxiv.org/html/2612.46015v1) also have limits. The team tested two unnamed services in September 2026 and adjusted their video sizes and frame rates. Company B took a transcript and supplied its own voice and timing. For the Korean speech sample, it received an English translation. The team left B out of the automated lip sync test.

## Sources

- [Lee et al., arXiv: Baram Technical Report: Real-Time Audio-Driven Talking-Avatar Video Generation (submission history)](https://arxiv.org/abs/2612.46015), 29 December 2026
- [Lee et al., arXiv: Baram Technical Report (full preprint, version 1)](https://arxiv.org/html/2612.46015v1), 29 December 2026

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
