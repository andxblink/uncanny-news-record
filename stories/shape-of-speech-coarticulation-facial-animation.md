# Speech-driven 3D faces hit the right mouth shapes but flatten the path between them

An NJIT preprint finds four talking-face methods trace flatter lip paths than real speech, and viewers preferred real motion in 237 of 323 sentence trials.

Animated faces driven by speech can land on the right mouth shapes and still move wrongly in between, according to a preprint submitted to arXiv on 2 October 2026. Danzel Serrano and Przemyslaw Musialski of the New Jersey Institute of Technology propose a way to measure that in-between motion, and report that all four current methods they tested trace flatter lip paths than captured human speech. The paper, [The Shape of Speech: A Geometric Measure of Coarticulation for Speech-Driven 3D Facial Animation](https://arxiv.org/abs/2610.03436v1), was under review when submitted, according to its arXiv comments.

## What is being measured

In real speech, each sound is shaped by its neighbours, a process called coarticulation. A /m/ between two spread vowels, for example, closes the lips along a path shaped by those vowels. According to the [paper](https://arxiv.org/pdf/2610.03436v1), common measures such as lip vertex error and lip-sync scores check how close the face is to a reference, or whether the timing matches the audio, but neither is designed to isolate the shape of that path.

The authors' measure compares the length of the lip path through a vowel, consonant and vowel with the shortest route through those three positions. Because it is a ratio, simply making the mouth move more does not improve the score. It needs only a forced alignment of the audio, so it can be used where no captured reference exists.

## What the paper reports

The four methods tested were DiffPoseTalk, ARTalk, FaceFormer and CodeTalker. All four flattened the lip trajectories. Compared with ground truth at matched frame rates, the first three showed clear deficits, which the authors equate to removing 15 to 60 percent of the fast component of real articulation. CodeTalker's deficit was marginal on the main measure and clear on a companion measure.

A preregistered study on Prolific then asked whether viewers notice. After exclusions it had 97 usable sessions and 3,523 judgments. Participants watched two lower-face clips side by side with the same audio and rated which matched it better.

Damping real lip motion was penalised. With that fast component removed entirely, viewers preferred the real version in 74.1 percent of trials. Exaggerated motion, by contrast, showed no detected penalty over the tested range. In full sentences, viewers preferred real motion over method output in 237 of 323 trials, or 73.4 percent. For single words, which last under a second, the share fell to 53.9 percent, with 17.0 percent rated equal.

## Limits

The study did not support one of its preregistered hypotheses: the score did not predict which individual word clip viewers would prefer. The authors write that their results "do not support using the score as a proxy for individual viewer judgments". Matching the score exactly would close only about 8 percent of the distance between a method's lip motion and real speech. The findings cover read English on one capture setup.

## Why it matters

This work identifies a specific, measurable way in which current animation falls short of human speech, one that standard lip-sync scores are not designed to catch, and links it to viewer preference at the sentence level.

## Sources

- [arXiv: The Shape of Speech: A Geometric Measure of Coarticulation for Speech-Driven 3D Facial Animation](https://arxiv.org/abs/2610.03436v1), 2 October 2026
- [Serrano, Musialski: paper (PDF)](https://arxiv.org/pdf/2610.03436v1), 2 October 2026

*This post was written with AI. Every claim was checked against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
