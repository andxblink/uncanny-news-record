# Benchmark tests whether minutes of recorded speech help TTS copy how a person talks

A CUHK-Shenzhen preprint finds longer voice prompts improve speech rhythm and intonation in cloned speech, with gains levelling off near 10 minutes.

Voice cloning from a few seconds of audio usually captures what a person sounds like, but offers only limited evidence of how they speak. A preprint submitted to arXiv on 14 October 2026, and listed among its new Sound submissions on 15 October, tests what happens when a text-to-speech model is given minutes of someone's speech instead. It reports that rhythm, emphasis and intonation moved closer to the real speaker as the prompt grew to about 10 minutes, with little further gain beyond that. The paper, [Long-Prompt Zero-Shot TTS: Benchmarking Prosody Reproduction Beyond Voice Cloning](https://arxiv.org/abs/2610.19774v1), is by Dekun Chen, Renjie Xu, Yingda Shen, Qinke Ni and Zhizheng Wu of The Chinese University of Hong Kong, Shenzhen. Wu is also affiliated with Amphion Technology. It is an arXiv preprint.

## Timbre versus manner

According to the [paper](https://arxiv.org/pdf/2610.19774v1), timbre is relatively stable within a speaker, so short prompts often capture voice identity well. Speech rate, pauses, emphasis and intonation vary with context and personal habit, so a few seconds show only one local example. The authors call the task of using long prompts at inference time, without retraining on the target speaker, Long-Prompt Zero-Shot TTS.

## The benchmark

LP-TTS-Bench covers 37 speakers, 17 Chinese and 20 English, with 63.95 hours of prompt audio and 2,728 held-out test utterances. Each synthetic sentence is compared with a real recording of the same speaker saying the same text. Besides word error rate and voice similarity, the benchmark scores speech rate, pauses, prominence, intonation, pitch range and two model-based prosody measures.

## What the paper reports

The authors built a reference system, LPTTS, on the Qwen3TTS model. An added encoder compresses a long prompt into 32 fixed vectors, and the existing speaker encoder still handles timbre. It was trained on about 50,000 hours of Chinese and English recordings, then refined with a teacher model tuned on about 20 hours from one expressive game-voice speaker who is not in the benchmark.

With 10-minute prompts, LPTTS scored better than the base model with a 10-second prompt on most prosody metrics. It also beat versions of the base model fine-tuned separately on each of the 37 speakers on six of eight prosody metrics in each language, with lower error rates and comparable voice similarity. Those fine-tuned models paid for their prosody gains with intelligibility: error rates rose from 0.73 to 1.78 percent in Chinese and from 1.32 to 1.93 percent in English.

In a listening test of 100 items balanced across the two languages and speakers, three listeners proficient in the relevant language rated each output for how closely its prosody matched the real recording, on a 1 to 5 scale. LPTTS scored 3.529 in Chinese and 3.533 in English, against 2.941 and 3.133 for the short-prompt base model.

When the authors varied only the prompt length, from 30 seconds to 30 minutes, prosody metrics typically peaked around 10 minutes, while voice similarity stayed roughly flat. They describe the gains as non-monotonic and saturating beyond 10 minutes.

## Why it matters

Conventional voice cloning measures check whether a clone is intelligible and sounds like the speaker. This benchmark scores manner of speaking separately, against real recordings of the same sentences. Its results suggest that minutes of someone's recorded speech, rather than seconds, bring a synthetic voice closer to how that person actually talks, without training a separate model for them.

## Sources

- [arXiv: Long-Prompt Zero-Shot TTS: Benchmarking Prosody Reproduction Beyond Voice Cloning](https://arxiv.org/abs/2610.19774v1), submitted 14 October 2026
- [Chen et al.: paper (PDF)](https://arxiv.org/pdf/2610.19774v1), submitted 14 October 2026
- [arXiv: Sound new submissions listing](https://arxiv.org/catchup/cs.SD/2026-10-15?abs=False&page=1), 15 October 2026

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
