# Disney Research method moves an actor's performance to a new face from 20 shapes

A SIGGRAPH 2022 paper transfers facial performances under anatomical limits, and viewers ranked it best in 9 of 10 animations, ties included.

When a digital character speaks or frowns in a film, the motion has often been captured from a real actor and transferred to the character's face. That transfer step, called performance retargeting, is where a convincing capture can still turn uncanny. A 2022 paper from DisneyResearch|Studios and ETH Zurich describes a method designed to keep that step both cheap to set up and free of artifacts. [Local Anatomically-Constrained Facial Performance Retargeting](https://studios.disneyresearch.com/2022/07/24/local-anatomically-constrained-facial-performance-retargeting/) is by Prashanth Chandran, Loïc Ciccone, Markus Gross and Derek Bradley. It was published online in ACM Transactions on Graphics on 22 July 2022, in the July issue, according to its [Crossref record](https://api.crossref.org/works/10.1145/3528223.3530114), as a SIGGRAPH 2022 paper.

## The problem

According to the [paper](https://studios.disneyresearch.com/app/uploads/2022/07/Local-Anatomically-Constrained-Facial-Performance-Retargeting-1.pdf), retargeting is "the primary method of generating facial animation for high-end visual effects", yet the two methods common in studios are both nearly two decades old. Blendshape retargeting copies weights between matching rigs for the source and target, but needs very many sculpted shapes. Deformation transfer works on individual geometric elements and is prone to artifacts. The authors write that the quality bar in human-to-human retargeting is "extremely high in order to avoid the uncanny valley".

## How it works

The method runs in two steps. It first transfers local expression detail patch by patch to the target face. It then predicts the whole face surface under anatomical constraints, so the result stays within shapes the target character could plausibly make. Artists keep familiar blendshape-style controls for fine adjustments. All results in the paper use 20 or fewer input shapes per character.

## What the paper reports

The authors compared their method with a 20-shape blendshape model, deformation transfer and simple delta transfer. They report that the other methods produced unrealistic shapes around the eyes and mouth, copied the source actor's wrinkles onto the target, or lost the intended expression. They also report results comparable to a public 236-shape production-style rig.

In a user study, 45 participants judged 10 static expression transfers and 10 animated performances. They ranged from people unfamiliar with computer graphics to people familiar with retargeting methods. The new method was picked as the best retarget in 7 of 10 expressions and 9 of 10 animations, and as the most realistic in 8 of 10 animations. Ties were counted twice.

Retargeting took about one minute per frame on a desktop CPU. The authors note one limit: the input shapes for each character must be in semantic correspondence, and creating them by capture or sculpting "requires time and effort from artists".

## Why it matters

The paper notes that "even the slightest inaccuracies can make the result look uncanny", and its comparisons show what those look like: eyes that close when they should not, or wrinkles carried over from the source actor. It names avoiding the uncanny valley as the bar for human-to-human transfer. The user study compared retargeting methods with one another. It did not measure uncanny reactions, or how much of that risk comes from retargeting rather than capture or rendering.

## Sources

- [DisneyResearch|Studios: Local Anatomically-Constrained Facial Performance Retargeting](https://studios.disneyresearch.com/2022/07/24/local-anatomically-constrained-facial-performance-retargeting/), 24 July 2022
- [Chandran, Ciccone, Gross, Bradley: paper (PDF)](https://studios.disneyresearch.com/app/uploads/2022/07/Local-Anatomically-Constrained-Facial-Performance-Retargeting-1.pdf), July 2022
- [Crossref: ACM Transactions on Graphics record](https://api.crossref.org/works/10.1145/3528223.3530114), 22 July 2022

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
