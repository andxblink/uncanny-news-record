# Lip readers taught a digital human's mouth to speak clearly but missed its flaws

Lip-reading software helped train a digital human's mouth to be far easier to read, but it barely noticed flaws a person saw in the videos.

Using lip-reading software as a teacher made a realistic computer-generated character's mouth far easier for machines to read. But the same software barely reacted to visible flaws that a person watching the videos spotted. That is the finding of [a paper posted to arXiv on 3 December 2026](https://arxiv.org/abs/2612.05183) by Kaloyan Chernev of Aifnet. The title sums it up: lip readers are "good teachers but blind critics".

## What was tested

The character, called Tess, was made with MetaHuman Creator, Epic Games' tool for building photoreal people for its game engine, starting from a preset named "Grace". Its lines were spoken by a synthetic voice from ElevenLabs. The [paper](https://arxiv.org/html/2612.05183v1) says the work serves TuringTest.dev, which measures how human an AI comes across and needs a face for its characters. When the engine animated the mouth from the audio alone, the lips moved plausibly but, in the author's measurements, too little to form words clearly.

To fix this, the author took LatentSync 1.6, an existing AI model that redraws the lower half of a face in a video to match the sound, and trained it further on renders of Tess. During that extra training, an automatic lip reader called auto_avsr watched the silent output and scored how well it could read the words; the model learned to raise that score. A second lip reader, AV-HuBERT, from a different family of models, acted as an independent judge and never took part in training.

## The readability result

The test used 60 Harvard sentences: short, standard test sentences written by others outside the project and not used during its development. The measure is word error, the share of words a lip reader gets wrong. On the character as the engine drew it, without the AI pass, auto_avsr got 74.8% of words wrong and AV-HuBERT 78.2%, according to Table 3 of the paper. That is roughly three words in four. The unmodified LatentSync model brought this to 53.9% and 67.0%. The final system reached 22.1% and 31.9%.

A control showed that the lip reader caused the gain. The same extra training without the lip reader left error at 67.8% and 77.4%, close to the untouched character. With it, error fell to 20.9% and 30.7%. The judge's error fell by 46.7 points between the two, which the author reads as evidence that the gain was not limited to the reader used in training. Both readers were trained on related collections of video, the paper notes.

## What the readers missed

The person who watched the results was the author, who also led the project and knew which video came from which version. In those videos the image flickered around the mouth, the jaw, chin and cheeks twitched, the face showed too little expression, and the inside of the mouth was a soft, dark blur where the teeth should have been.

The author then added measured amounts of similar flaws to the videos on purpose. At the strength at which a person first noticed them, they changed the lip readers' scores by about a thirtieth of the improvement the training had brought, or less. Blurring the untouched character's mouth even made it easier for both readers to read. A lip reader used to steer training would therefore not punish, and might reward, the very softness a person objects to, the paper concludes.

The author traced the twitch to the way LatentSync places the face: it locates the face afresh in every frame, so the redrawn area jumped by about two pixels from frame to frame. Smoothing those positions over neighbouring frames removed most of it. Other changes reduced a stutter and visible joins between video segments, and made the blurred mouth clearer, partly by lighting the character so its teeth show. The mouth still stayed softer than in the engine's own render, and the upper teeth remained faint in some examples.

## Limits

The study covers one character, one synthetic voice and one viewer who knew what was being shown, with no formal study of how people perceive the videos. The paper proposes one in an appendix. It reports $73.34 of rented GPU time in total. The acknowledgments state that most of the engineering, the experiments and the drafting were done by Claude, an AI coding agent, under the author's direction. The paper is a preprint.

For anyone judging synthetic faces, the result is a reminder that a mouth machines can read is not the same as a mouth that looks right to people.

## Sources

- [arXiv: Lip Readers Are Good Teachers but Blind Critics: Lip-Reading-Supervised Latent Diffusion for a Photoreal Digital Human](https://arxiv.org/abs/2612.05183), 3 December 2026
- [arXiv: full text (HTML, v1)](https://arxiv.org/html/2612.05183v1), 3 December 2026

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
