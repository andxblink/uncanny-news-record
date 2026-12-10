# Speech-driven 3D faces hit the right mouth shapes but flatten the path between them

An NJIT preprint finds four talking-face programs trace flatter lip paths than real speech, and viewers preferred real motion in 237 of 323 sentence trials.

Computer-animated faces that move their lips to a voice recording can reach the right mouth shapes and still move wrongly in between, according to a preprint submitted to the arXiv research archive on 2 October 2026. Danzel Serrano and Przemyslaw Musialski of the New Jersey Institute of Technology propose a way to measure that in-between motion. All four animation programs they tested moved the lips along flatter paths than real people do. The [paper](https://arxiv.org/abs/2610.03436v1) was under review when submitted, according to its arXiv listing.

## What is being measured

When people talk, the lips start preparing for the next sound while still finishing the current one. Speech scientists call this coarticulation. The [paper](https://arxiv.org/pdf/2610.03436v1) gives an example: in "too", the lips already narrow for the "oo" while the "t" is being formed. So the path between two sounds carries part of the speech.

The usual checks for animated speech measure how far animated lips are from a recorded real face, or whether they move in time with the audio. Neither, the authors write, is designed to look at the shape of the path.

Their measure takes a vowel, a consonant and a vowel in a row and compares the length of the lip path with the shortest route through those three mouth positions. Because it is a ratio, simply making the mouth move more does not raise the score. It needs only a forced alignment, software that marks when each sound starts and ends in the audio, so it works even without a recording of a real face to compare against.

## What the paper reports

The researchers tested four published research programs that turn audio into 3D face motion: CodeTalker, FaceFormer, DiffPoseTalk and ARTalk. Compared with captured motion of real speakers reading English, all four traced flatter lip paths. For three the gap was clear. For CodeTalker it was marginal on the main measure and clear on a second one.

To give the gap a scale, the authors smoothed real recordings to remove the quick, fine movement of the lips. The three clear gaps equal removing 15 to 60 percent of that fast movement.

A study, its questions and analysis fixed before data collection, then tested whether viewers notice. Paid volunteers recruited through Prolific, an online research platform, took part on desktop computers. After excluding sessions that failed an obvious control comparison, 97 sessions with 3,523 judgments remained. Each trial showed two clips of the same generic, non-photorealistic 3D face, cropped to the lower half, playing the same audio. Only the motion differed, and the clips showed the jaw and chin moving as well as the lips. Viewers rated on a seven-point scale which clip matched the voice better.

Viewers penalised weakened lip motion. When the fast movement was removed entirely, the real version won 74.1 percent of trials. Exaggerated motion, by contrast, showed no detected penalty over the range tested. In full sentences, viewers preferred real motion over the programs' output in 237 of 323 trials, or 73.4 percent. For single words, clips lasting under a second, real motion was preferred in 53.9 percent of trials and the two were rated equal in 17.0 percent.

## Limits

Two of the study's three planned tests were not supported. The score did not predict which individual word clip viewers would prefer. And viewers did not prefer real motion over both weakened and exaggerated versions, as the second test predicted, only over weakened ones. The authors write that their results "do not support using the score as a proxy for individual viewer judgments", meaning it cannot stand in for asking viewers about a single clip. It also covers only part of what separates animated from real lips: changing an animation so that it matches the real score exactly moves the lips by only about 8 percent of the distance between that animation and the real motion. The findings cover read English recorded with one capture setup.

## Why it matters

The paper names a specific way animated faces fall short of human speech, one that common lip-sync checks are not designed to isolate, and links it to what viewers preferred in whole sentences.

## Sources

- [arXiv: The Shape of Speech: A Geometric Measure of Coarticulation for Speech-Driven 3D Facial Animation](https://arxiv.org/abs/2610.03436v1), submitted 2 October 2026
- [Serrano, Musialski: paper (PDF)](https://arxiv.org/pdf/2610.03436v1), submitted 2 October 2026

*This post was written with AI. Every claim was checked against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
