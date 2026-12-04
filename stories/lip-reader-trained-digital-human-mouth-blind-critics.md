# Lip readers taught a digital human's mouth to speak clearly but missed its flaws

An arXiv paper fine-tuned a lip-sync model with an automatic lip reader. Word error fell sharply, but the readers ignored defects a viewer saw.

Training a lip-sync model against an automatic lip reader made a photoreal game-engine character's mouth far easier for machines to read, but the same lip readers barely reacted to the flicker, twitch and smudged mouth that a person watching the videos reported. That is the finding of [a paper posted to arXiv on 3 December 2026](https://arxiv.org/abs/2612.05183) by Kaloyan Chernev of Aifnet. The title sums it up: lip readers are "good teachers but blind critics".

## What was tested

The character is an Epic MetaHuman called Tess, built from the "Grace" preset in MetaHuman Creator. Its lines were voiced by an ElevenLabs voice. The [paper](https://arxiv.org/html/2612.05183v1) says the work serves TuringTest.dev, which measures how human an AI comes across and needs a face for its characters. Audio-driven animation gave the character plausible but, in the author's measurements, under-articulated lips.

To fix this, the author fine-tuned LatentSync 1.6, a latent-diffusion lip-sync model, using the loss of one automatic lip reader, auto_avsr. A second reader from another model family, AV-HuBERT, served as an independent judge that never entered training. Both read the muted video.

## The readability result

On 60 Harvard sentences that were written by others and unseen during development, the plain render had 74.8% word error for auto_avsr and 78.2% for AV-HuBERT, according to Table 3 of the paper. Stock LatentSync reached 53.9% and 67.0%. The final system reached 22.1% and 31.9%.

A control isolated the lip reader's role. A fine-tune trained the same way but without the lip-reading term read 67.8% and 77.4%, close to the plain render. With the term, it read 20.9% and 30.7%. The judge's word error fell by 46.7 points between the two, which the author reads as evidence against a gain tied only to the training reader. Both readers do share training data from the same family, the paper notes.

## What the readers missed

The project owner, who knew which condition was which, reported flicker, a twitch, a lack of expression and a mouth interior described as a "smudge blob". The author then added calibrated versions of these defects to the videos. At the size a person first noticed, they moved neither reader by more than 0.03 nats, against a fine-tuning gain of over 1 nat. Blurring the plain render's mouth made it more readable to both readers. Used as a reward, the paper concludes, a reader would not penalise, and might reward, the softening a person objects to.

The author traced the twitch to LatentSync's per-frame face alignment and fixed it with temporal smoothing. Other fixes addressed seams, stutter and the mouth interior.

## Limits

The study covers one character, one synthetic voice and one non-blind viewer, with no human study. The paper proposes one in an appendix. It reports $73.34 of rented GPU time in total. The acknowledgments state that most of the engineering, the experiments and the drafting were done by Claude, an AI coding agent, under the author's direction. The paper is a preprint.

For anyone judging synthetic faces, the result is a reminder that a mouth machines can read is not the same as a mouth that looks right to people.

## Sources

- [arXiv: Lip Readers Are Good Teachers but Blind Critics: Lip-Reading-Supervised Latent Diffusion for a Photoreal Digital Human](https://arxiv.org/abs/2612.05183), 3 December 2026
- [arXiv: full text (HTML, v1)](https://arxiv.org/html/2612.05183v1), 3 December 2026

*This post was written with AI. Every claim was checked against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
