# LipSync 2D adds singing but struggles to keep mouths open over backing music

In a test with four singers, LipSync 2D called for an open mouth in 96.5% of vowel frames with vocals alone and 60.8% with backing music.

Lumonopolis [released LipSync 2D version 0.5.0](https://github.com/Lumonopolis/lipsync-2d/releases/tag/v0.5.0) on 1 January with support for singing. In the [developer’s tests](https://github.com/Lumonopolis/lipsync-2d/blob/v0.5.0/BENCHMARKS.md), adding backing music made the animation software more likely to close a character’s mouth while the singer was still holding a note.

LipSync 2D [predicts a mouth shape every 20 milliseconds](https://huggingface.co/Lumonopolis/lipsync-2d). With the voice alone, the software called for an open mouth in 96.5% of the frames marked as vowels. When the testers mixed in music at the same level as the voice, a difference of 0 decibels, [the figure fell to 60.8%](https://github.com/Lumonopolis/lipsync-2d/blob/v0.5.0/eval/results_vocalgate_v4e_gate.json). Both results come from the [default automatic setting](https://github.com/Lumonopolis/lipsync-2d/blob/v0.5.0/BENCHMARKS.md).

## What counts as an open mouth

Imagine a singer holding an “ah” while the animated face switches to an “oh”. The mouth is still open. That frame could count as a success on [this measure](https://github.com/Lumonopolis/lipsync-2d/blob/v0.5.0/eval/results_vocalgate_v4e_gate.json) even though the lips have taken the wrong shape. The figures alone say nothing about how convincing a viewer would find the performance.

A long note can account for many frames. The [test covered 635 clips](https://huggingface.co/Lumonopolis/lipsync-2d) from four singers in a collection called VocalSet. Lumonopolis kept all four voices out of training and used recordings of 14 other singers from the collection to teach the software how to follow a voice.

For [one of the four singers](https://github.com/Lumonopolis/lipsync-2d/blob/v0.5.0/eval/results_vocalgate_v4e_gate.json), the open-mouth figure went from 97.2% without accompaniment to 44.0% with it. The [results with backing music](https://github.com/Lumonopolis/lipsync-2d/blob/v0.5.0/eval/results_vocalgate_v4e_gate.json) also varied by singing technique. The mouth stayed open in 41.2% of vowel frames for breathy singing and 78.4% for belting.

The [test report](https://github.com/Lumonopolis/lipsync-2d/blob/v0.5.0/BENCHMARKS.md) also compares LipSync 2D with two other animation tools, Rhubarb and pyoko. Lumonopolis used both as supplied, without training them on VocalSet. The report gives no score for either tool on the VocalSet clips with backing music.

## When the singer falls silent

An animated singer who moves their lips through an instrumental break can look as if they’re singing the guitar part. A filter called [VocalGate](https://huggingface.co/Lumonopolis/lipsync-2d) tries to prevent that. Lumonopolis says the filter can also keep the mouth closed during quiet singing behind the music. For a clean recording of the voice alone, it recommends switching noise reduction off.

An animator with a digital score for a synthetic voice has another option. From a [Synthesizer V 2 project](https://github.com/Lumonopolis/lipsync-2d/blob/v0.5.0/README.md), LipSync 2D can read a musician’s instructions for how far to open the mouth. From an [OpenUtau project](https://github.com/Lumonopolis/lipsync-2d/blob/v0.5.0/python/lipsync_2d/performance.py#L1141-L1154), it reads changes in pitch and loudness but no instructions for mouth opening. The [new release](https://github.com/Lumonopolis/lipsync-2d/releases/tag/v0.5.0) can turn cues from either project into movements for a character in Live2D or Blender. The [VocalSet figures](https://github.com/Lumonopolis/lipsync-2d/blob/v0.5.0/BENCHMARKS.md) cover only what the software could work out from the sound.

## Sources

- [Lumonopolis: LipSync 2D v0.5.0 release notes](https://github.com/Lumonopolis/lipsync-2d/releases/tag/v0.5.0), 1 January 2027
- [Lumonopolis: LipSync 2D benchmarks, architecture and verification](https://github.com/Lumonopolis/lipsync-2d/blob/v0.5.0/BENCHMARKS.md), 31 December 2026 (UTC)
- [Lumonopolis: VocalGate v4e test results](https://github.com/Lumonopolis/lipsync-2d/blob/v0.5.0/eval/results_vocalgate_v4e_gate.json), 31 December 2026 (UTC)
- [Lumonopolis: LipSync 2D v0.5.0 model card](https://huggingface.co/Lumonopolis/lipsync-2d), 1 January 2027
- [Lumonopolis: LipSync 2D v0.5.0 README](https://github.com/Lumonopolis/lipsync-2d/blob/v0.5.0/README.md), 1 January 2027
- [Lumonopolis: LipSync 2D v0.5.0 OpenUtau import code](https://github.com/Lumonopolis/lipsync-2d/blob/v0.5.0/python/lipsync_2d/performance.py#L1141-L1154), 1 January 2027

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
