# Fake-voice detectors can learn clip length instead of what fake speech sounds like

An audit of 20 audio deepfake datasets finds clip length, silence or loudness can sort real from fake, and a commercial detector flags more short real speech.

Many public collections of recordings used to train fake-voice detectors can be sorted into real and fake without listening to the voice at all. Clip length, silence or loudness is often enough. That is the finding of a [paper](https://arxiv.org/pdf/2612.07089v1) posted to the [arXiv](https://arxiv.org/abs/2612.07089) research archive on 4 December 2026 by Nicolas M. Müller and seven co-authors from Fraunhofer AISEC in Germany, the US company Resemble AI and universities in Poland and Romania. The authors also report that a commercial detector, which they do not name, wrongly flagged real speech as fake far more often when the same real recordings were cut shorter.

## Detectors and shortcuts

A deepfake detector is software that listens to a recording and estimates whether a human spoke it or a machine made it. Such detectors learn from large collections of labelled real and synthetic clips. A shortcut is a property that happens to differ between the real and fake clips in a collection because of how it was assembled, not because of how the fake voice was made. A detector can learn the shortcut and score well in tests, the authors write, "without actually understanding what synthetic speech sounds like."

## What the audit found

The team measured how long each clip lasts, how much silence it contains and how loud it is for every clip in 20 widely used collections, 2.9 million files in total. They also transcribed up to 10,000 clips per class, real or fake, in each collection, 364,377 clips in all, to check what words are spoken. For length, silence and loudness they fitted the simplest possible rule, such as "call a clip fake if it lasts between 0.8 and 3.1 seconds". For the spoken words they trained a basic statistical model that counts which words appear, and tested it on clips it had not seen.

They report each test's equal error rate. In plain words, this is the share of mistakes at the setting where the test wrongly calls real clips fake exactly as often as it wrongly calls fake clips real. A test no better than a coin toss scores 50 percent. Lower means the property gives the answer away.

In 15 of the 20 collections, at least one single property reached 35 percent or lower. Silence before the speech starts sorted one collection, MLAAD with its paired real recordings, at 2.9 percent. In FakeOrReal, a popular collection, fake clips last 2.3 seconds on average and real ones 5.2 seconds, so length alone reached 16.1 percent. The spoken words alone reached 9.6 percent there, because the real and fake clips read different kinds of text. Combining the simple properties brought four collections below 10 percent.

## What detectors learned

The team trained three research detectors on FakeOrReal. They were right 98.5 to 99.8 percent of the time on its unaltered test clips. A false positive is a real voice wrongly flagged as fake. When only the real test clips were cut to their first second, false positives rose from 0.1 to 0.3 percent to between 4.2 and 4.8 percent. On recordings from another collection, cutting real clips to one second raised false positives from 20.6 to 23.8 percent to between 85.5 and 100 percent. Making all clips the same length before training did not remove the effect.

The commercial detector was tested on 12 collections that the authors say are not in its training data. On CommonVoice, a crowdsourced collection of real speech recorded on consumer microphones, false positives on real speech rose from 2.1 percent for clips cut to 4 seconds to 20.1 percent at 1 second. On EchoFake, a collection of replayed recordings, they rose from 21.5 to 40.9 percent. Real speech drifted toward "fake" on all 12 collections, while shortening fake speech barely moved its scores. For a real person, that means a short genuine recording is more likely to be called fake by this detector.

## What the paper does not show

The authors withhold the commercial detector's provider and design, so its behaviour is described as "consistent with" a learned rule that short means fake, not proven to come from one. Shortening a clip also removes some of the speech a detector can use as evidence, which the authors acknowledge. The simple rules are diagnostic tools, not working detectors. Speaker gender, also audited, gave no shortcut in any collection.

The authors recommend that each dataset's description list its single-property error rates and that the most affected collections be rebalanced or dropped from training.

## Sources

- [arXiv: Right for the Wrong Reasons: Trivial Shortcuts in Audio Deepfake Datasets](https://arxiv.org/abs/2612.07089), 4 December 2026
- [Müller et al.: Right for the Wrong Reasons (PDF)](https://arxiv.org/pdf/2612.07089v1), 4 December 2026

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
