# Koel releases eight offline voices with control over individual sounds

Koel’s software came first in the company’s test of how well 31 voice systems followed instructions about English sounds and word stress.

Koel Labs [released Koel On-Device Speak 01 on 1 January](https://huggingface.co/KoelLabs/on-device-tts/commits/main). The [eight synthetic voices](https://huggingface.co/KoelLabs/on-device-tts) can read aloud offline. A writer can tell a voice how to say a word in one spot and leave it free to say the same word differently a few syllables later.

Take the sentence [Koel uses in its examples](https://huggingface.co/KoelLabs/on-device-tts), “I read the books you read.” Make the first *read* rhyme with *seed* and the second with *bed*. The speaker is talking about a present habit and the other person’s past reading. Swap the vowels and it’s the speaker who read those books in the past. The spelling stays the same.

A writer can also [stretch a single vowel or make its pitch rise and fall](https://huggingface.co/KoelLabs/on-device-tts). In a French example, the words *Jeanne lit* stay the same. Emphasising *Jeanne* answers the question of who is reading. Putting the emphasis on *lit* tells us what Jeanne is doing.

[Koel’s browser demo](https://koellabs.com/demo/speak) offers two American English voices and two British ones, two for Hindi and one each for Spanish and French. Koel says the initial download is 17.06 MB and the browser processes the text on the device.

## How Koel scored pronunciation

Speak came [first among 31 systems](https://huggingface.co/KoelLabs/on-device-tts/blob/main/evaluation/pronunciation.csv) in Koel’s own English pronunciation comparison. Koel [adapted pronunciation instructions to each system’s controls](https://huggingface.co/spaces/KoelLabs/TTS-pronunciation-control-EN/blob/main/README.md). In the books example, Atlas could take separate instructions for each *read*. Rime’s dictionary would apply one pronunciation to both.

For Speak, Koel used [Heart and Puck, its two American voices, in a special mode called “articulation”](https://huggingface.co/KoelLabs/on-device-tts). It supplied the sequence of sounds in advance. That tests how closely the voices follow directions. It leaves open how often either voice would pick the intended vowel in *read* from the sentence alone.

[Speak led the field on word stress and came third on brand names in sentences](https://huggingface.co/KoelLabs/on-device-tts/blob/main/evaluation/pronunciation.csv). For each of [four tasks](https://huggingface.co/KoelLabs/on-device-tts), Koel calculated the share of competing systems each entry beat, counting a tie as half a win. Averaging those shares gave Speak its score of 95.83%. That figure can’t tell us what percentage of words it pronounced correctly.

Koel kept [the PhonBench test](https://huggingface.co/spaces/KoelLabs/TTS-pronunciation-control-EN/blob/main/README.md) out of that average. The voices read 247 English words and names one at a time, following instructions based on human recordings. Koel counted a swap between similar sounds, such as *b* and *p*, as a smaller error than leaving a sound out. Speak’s [phone feature error rate of 4.95% put it 11th out of 31](https://huggingface.co/KoelLabs/on-device-tts/blob/main/evaluation/pronunciation.csv).

In a [comparison of voice quality](https://huggingface.co/KoelLabs/on-device-tts), each system produced 942 clips in English. Koel let the systems choose their own pronunciations. Software compared features such as speech rhythm across each set of clips with those in human recordings. Speak placed [third out of 14 when the score excluded speaker identity](https://huggingface.co/KoelLabs/on-device-tts/blob/main/evaluation/quality.csv). Adding speaker identity to the calculation put it fifth.

Neither result tells a listener how natural a particular line will sound. [Koel itself flags a problem with excited dialogue](https://huggingface.co/KoelLabs/on-device-tts). Even when the words suggest excitement, the voice can keep too steady a pace.

## Sources

- [Koel Labs: Release Koel On-Device Speak 01, commit history](https://huggingface.co/KoelLabs/on-device-tts/commits/main), 1 January 2027
- [Koel Labs: Koel On-Device Speak 01, model card](https://huggingface.co/KoelLabs/on-device-tts), 1 January 2027
- [Koel Labs: Koel On-Device Speak 01, browser demo](https://koellabs.com/demo/speak), accessed 1 January 2027
- [Koel Labs: English pronunciation results](https://huggingface.co/KoelLabs/on-device-tts/blob/main/evaluation/pronunciation.csv), 1 January 2027
- [Koel Labs: English TTS Pronunciation Control Leaderboard, test methods](https://huggingface.co/spaces/KoelLabs/TTS-pronunciation-control-EN/blob/main/README.md), 1 January 2027
- [Koel Labs: Voice quality results](https://huggingface.co/KoelLabs/on-device-tts/blob/main/evaluation/quality.csv), 1 January 2027

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
