# One setting sharply weakens four deepfake detectors on one of ten voice cloners

A preprint finds that one voice cloner fooled four deepfake detectors far more often at the lowest setting tested. No other system showed a jump that big.

Changing one setting in a voice-cloning system can make its fakes much harder for deepfake detectors to recognise. In a [preprint by three University of Michigan researchers](https://arxiv.org/abs/2612.35993), submitted to arXiv on 21 December, four published detectors did far worse on one system, E2-TTS, when that setting was turned to the lowest value tested.

None of the nine other systems tested showed a jump of that size, and one became easier to detect at its lowest setting.

## What the setting does

Voice-cloning software copies a voice from a few seconds of audio and reads new text in it. The setting, called temperature, controls how random each output is. E2-TTS builds speech out of random noise, and [temperature sets how strong that starting noise is](https://arxiv.org/pdf/2612.35993).

Collections used to train and test detectors mostly contain fakes made at each system's standard setting, the authors write. Theirs has 178,495 fake clips from ten openly available systems, at up to eight settings each, and 34,502 real ones.

## What happened to the detectors

The paper reports the equal error rate. This is the share of mistakes when a detector is adjusted so that it misses fakes as often as it wrongly flags real speech. At 50 percent, it does no better than a coin toss. Above 50 percent, it tends to rate the fakes as more real than the real recordings.

For E2-TTS at its standard setting, the four detectors [had error rates of 12.2 to 25.5 percent](https://arxiv.org/pdf/2612.35993). At the lowest setting, the rates were 62.1 to 88.4 percent. Two steps up, they were back down to 19.6 to 39.0 percent. Failed clips, such as silent ones, were not scored.

Eight other systems could be scored at the lowest setting. There, [the change ranged from a fall of 8.7 percentage points to a rise of 14.8](https://arxiv.org/pdf/2612.35993). Fakes from one of them, Spark-TTS, gave all four detectors error rates above 50 percent, but they did so at the standard setting too. All four found StyleTTS 2 easier at the lowest setting, though a different control was varied for that system. The tenth, CosyVoice 2, produced too few usable clips to be scored there.

## A cost in quality

A separate test with one voice and one sentence suggests a trade-off. According to software, E2-TTS's clone resembled its target less at the lowest setting: the similarity score [fell from 0.857 to 0.636](https://arxiv.org/pdf/2612.35993), where 1 would be a perfect match. The paper reports no listening test, so whether people would notice is unknown.

## What the study cannot say

All four detectors were [trained on a 2019 collection](https://arxiv.org/pdf/2612.35993) of real and fake speech and had never encountered these systems. The results do not show how detectors trained on newer fakes would have done. The real recordings came from only two speakers, a woman reading aloud and Barack Obama.

The authors recommend training and testing detectors across the whole range of settings. In a small trial on fakes of Obama's voice from another collection, a detector trained on mixed settings [had a 9.6 percent error rate](https://arxiv.org/pdf/2612.35993), against 13.5 percent for one trained on a single low setting. Each figure is uncertain by about 1.5 points.

The paper says it has been accepted for an IEEE consumer electronics conference in January 2027. [YouTube funded part of the work](https://arxiv.org/pdf/2612.35993).

## Sources

- [arXiv: One Free Knob: Sampling Temperature as an Untested Axis in Speech Deepfake Detection](https://arxiv.org/abs/2612.35993), 21 December 2026
- [Subramani, Sudan and Malik: One Free Knob (PDF)](https://arxiv.org/pdf/2612.35993), 21 December 2026

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
