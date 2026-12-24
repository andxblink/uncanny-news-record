# Detectors often miss AI voice watermarks after simulated phone calls

A preprint by Meta authors simulated phone calls offline and made no real ones. No watermark it scored met its targets on all eight mobile paths.

A hidden mark meant to show that a voice is made by AI can be hard to find once the speech has been through a phone network's compression. So says a [preprint by five authors with Meta e-mail addresses](https://arxiv.org/pdf/2612.29798), submitted to arXiv on 17 December. Every call was simulated on computers: the authors made no real calls and tested no carrier's network.

## What was tested

An audio watermark is a faint pattern added to speech. People are not meant to hear it, but software called a detector can find it. A company could mark its AI phone agent's voice so that software at the other end recognises it.

A codec, the software that compresses a call, may send a short description of the speech, from which the other end rebuilds the voice. The mark has to survive that.

The authors tested [seven versions of six published watermarks](https://arxiv.org/pdf/2612.29798): AudioSeal (two versions), Perth, AWARE, WavMark, Timbre and CRAW. For the main test, they added the marks to 300 clips of people reading audiobooks. Tests with three AI voice generators showed broadly the same pattern.

## What was lost

With the detectors' usual settings, the standard AudioSeal was found in all 300 clips before compression, but in [12 after one common mobile codec, AMR-NB](https://arxiv.org/pdf/2612.29798). Perth was still found in 250 and AWARE in 225.

A harder path compressed the speech for a mobile network, converted it to the landline format G.711 and compressed it again. There, Perth was found in 111 clips, AWARE in 60 and AudioSeal in none. The authors found no public figures on how often that happens.

On that path, CRAW was still found in 294, but software rated its sound quality lowest of all. No listeners were asked.

The authors set targets in advance: sound quality close to AudioSeal's, at least 90 percent of marks found, and at most one false alarm in 5,559 unmarked human clips. [No version met all three on all eight mobile paths](https://arxiv.org/pdf/2612.29798). CRAW and Timbre failed on quality, and WavMark was left out of this check.

## Sometimes the detector is at fault

Some marks survived but were missed. Two of the codecs delay the sound by a few thousandths of a second, which threw AudioSeal's detector out of step.

The other cause was the detection threshold: the score a clip must reach before the detector reports a mark. A threshold set on clean audio can be too strict for phone audio.

With a threshold set on phone audio and a search for the right starting point, AudioSeal's result after AMR-NB [rose from 12 to 296 of 300](https://arxiv.org/pdf/2612.29798). It also raised seven false alarms, more than the target allowed. On the harder path, it found only 128 marks. These thresholds assume that the detector knows which path a call took.

## Whose watermarks?

AudioSeal also comes from Meta: [its 2024 paper names researchers at the company's FAIR lab](https://arxiv.org/pdf/2401.17264). None of its authors wrote the new study, which does not mention the connection.

Also on 17 December, the voice company Deepgram announced a watermark made with a firm called DeepMark. It says the mark is [tested to stay detectable](https://deepgram.com/blog/deepgram-deepmark-flux-tts-watermarking) after the landline format G.711, among other changes. The preprint did not test Deepgram's product. It did test AWARE, [a published DeepMark method](https://arxiv.org/pdf/2510.17512), which was found in all 300 clips after G.711 alone. Deepgram's post does not mention mobile codecs or AWARE.

## What a result means

A missing mark [does not show that a caller is human](https://arxiv.org/pdf/2612.29798), the authors write. Nor does a detected mark prove who made the audio: the tools that add these marks are public.

## Sources

- [Luo et al.: Can a Callee Still Detect an AI Caller's Watermark? (preprint, PDF)](https://arxiv.org/pdf/2612.29798), 17 December 2026
- [Deepgram: What it takes to make voice AI more trustworthy](https://deepgram.com/blog/deepgram-deepmark-flux-tts-watermarking), 17 December 2026
- [San Roman et al.: Proactive Detection of Voice Cloning with Localized Watermarking (AudioSeal, PDF)](https://arxiv.org/pdf/2401.17264), version of 6 June 2024
- [Pavlović et al.: AWARE: Audio Watermarking via Adversarial Resistance to Edits (PDF)](https://arxiv.org/pdf/2510.17512), version of 16 March 2026

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
