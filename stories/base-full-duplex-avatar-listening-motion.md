# BASE gives voice AIs a full-body avatar without reading their internal states

A research layer animates gestures from reply audio and listening from the user's microphone. Without retraining it drove three open dialogue models, a cloud API and a speech cascade.

Researchers at United Arab Emirates University have described a system that gives a talking AI a moving 3D body without reading the AI's tokens or internal states. It works from the speech the AI emits, plus voice activity on the user's microphone. The paper, [BASE: A Backend-Agnostic Streaming Embodiment Layer for Full-Duplex Conversational Avatars](https://arxiv.org/abs/2611.30388v1), by Chenye Yang, Jin Jiang and Shengcai Liao, was posted to arXiv on 23 November 2026.

## The problem it targets

Spoken dialogue models can now listen and speak at the same time, a mode known as full duplex. Turning one into a convincing avatar needs more than lip movement: full-body gestures, signs of listening while the user talks, and sensible handling of interruptions. According to the authors, existing approaches tie the motion generator to one dialogue model by reading its internal states or training speech and motion together. The motion part then has to be retrained whenever the dialogue model changes, and it cannot be attached to cloud services that expose only audio.

BASE takes the opposite route. Its only input from the dialogue model is the audio it produces. A conversation state manager, driven by that reply audio and by voice activity on the user's microphone, switches between speaking, listening, idling, barge-in and turns the AI starts itself. Role, voice, motion style and 3D appearance are set independently. To run a gesture model built for offline 2-second clips on live speech, the authors generate motion in overlapping sliding windows. They also report that the remaining gap between live and offline motion came from errors building up in the model's own motion history, and they reduce it with a training step they call Drift-Aware History Perturbation, which takes about 50 minutes on one GPU.

## Reported results

On the BEAT2 motion dataset, the authors report a motion-quality score (FGD, where lower is better) of 0.342 for streaming BASE, against 0.333 for MIBURI, a method coupled to a dialogue model's internal tokens. They describe the two as on par. In a forced-choice study, viewers preferred BASE's body motion over MIBURI's in 82% of judgments, according to the [abstract](https://arxiv.org/abs/2611.30388v1).

The [full paper](https://arxiv.org/html/2611.30388v1) gives the study's scale. Twenty university volunteers aged 20 to 30 took part, three were excluded after failing an attention check, and results come from the remaining 17, with six clips per comparison. Faces were kept neutral so only body motion differed. The authors write that the clips were short, body-only and driven by human speech, so the study does not measure conversational experience, facial animation or latency.

Without retraining, the same layer drove five backends in live tests: three open full-duplex dialogue models (PersonaPlex, FLM-Audio and MiniCPM-o 4.5), the Gemini Live cloud API, and a cascade of separate speech recognition, language and text-to-speech models. The test system used two RTX 5090 GPUs. On the two backends that emit audio in 80 ms frames, the layer added about 0.75 seconds of latency. Motion driven by the cascade's synthetic speech scored worse, which the authors trace to text-to-speech prosody.

## Limits the authors state

Because the layer reads audio alone, motion quality depends on the prosody of the input speech, and gestures chosen purely for what the words mean are out of reach. The authors suggest transcripts of the emitted audio could supply such cues without coupling the layer to the backend. Listening cues are still produced, driven by voice activity on the user's microphone. Turn-taking relies on voice activity detection, so noisy, open settings would need echo cancellation or speaker-aware detection. Listening behaviour does not yet respond to what the user actually says.

The design choice matters for how synthetic people come across. Because the body follows the sound of the reply rather than the model's internals, the same gestures and listening cues can be attached to different voice AIs, whatever system produced the words. The paper tested five such backends, and its viewer study compared body motion only, not the conversational experience.

## Sources

- [arXiv: BASE: A Backend-Agnostic Streaming Embodiment Layer for Full-Duplex Conversational Avatars](https://arxiv.org/abs/2611.30388v1), 23 November 2026
- [arXiv: BASE full text (HTML)](https://arxiv.org/html/2611.30388v1), 23 November 2026

*This post was written with AI. Every claim was checked against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
