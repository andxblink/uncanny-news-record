# LvW-Clone reports its biggest gain in voice matching on clips with room echo

In the developer’s test, voice clones scored closer to the speaker on clips with echo and noise, but the score barely changed with noise alone.

[LvW-Clone’s developer reports](https://huggingface.co/Lucasgitguy-co/LvW-Clone/blob/d65fdaea4d8e1f9e17205d3bd62d5309c404dc9b/README.md) that a new voice cloning method made the biggest difference on recordings with both room echo and background noise. On those clips, a computer rated the synthetic voices a closer match to the speakers. With noise alone, the score barely changed.

The developer [released version 2 of LvW-Clone on 1 January](https://huggingface.co/Lucasgitguy-co/LvW-Clone/commits/main). It changes how [a speech generator called ZONOS3-Mini](https://huggingface.co/Lucasgitguy-co/LvW-Clone/blob/d65fdaea4d8e1f9e17205d3bd62d5309c404dc9b/README.md) picks up the sound of a person’s voice from a recording. The test was whether it could carry that voice over to a different sentence.

The [developer tested 96 clips of English speech from 32 speakers](https://huggingface.co/Lucasgitguy-co/LvW-Clone/blob/d65fdaea4d8e1f9e17205d3bd62d5309c404dc9b/README.md). For each clip, the generator produced three versions of another sentence the same person had recorded. A separate program called WavLM compared each synthetic voice with the clean recording of the speaker. A higher score means a closer match by that measure.

The [list of recordings](https://huggingface.co/Lucasgitguy-co/LvW-Clone/blob/main/evaluation/gate3.json) shows three clips per speaker. The [test code](https://github.com/Gitguy268/lvw-clone/blob/3211c52bd487a092afb7a3c2bbd7b66da51aa4af/lvw_clone/encoder_gateset.py) adds background noise to all three. One clip has noise alone and another also has room echo. For the third, labelled “phone”, the code [filters out very low and very high frequencies](https://github.com/Gitguy268/lvw-clone/blob/3211c52bd487a092afb7a3c2bbd7b66da51aa4af/lvw_clone/encoder_evalset.py) to simulate a phone call. The groups used different recordings and different levels of noise, so the comparison cannot tell us how much of the difference came from echo alone.

## Two ways to describe the same voice

In the [setup the developer used](https://huggingface.co/Lucasgitguy-co/LvW-Clone/blob/d65fdaea4d8e1f9e17205d3bd62d5309c404dc9b/README.md), the generator gets a description of the speaker in the form of 192 numbers. A piece of software called an encoder produces those numbers. The developer trained a new encoder to take a noisy recording and come up with the description the original encoder would give for the clean one.

[One setting in LvW-Clone](https://huggingface.co/Lucasgitguy-co/LvW-Clone/blob/d65fdaea4d8e1f9e17205d3bd62d5309c404dc9b/README.md) uses both encoders. The new encoder takes the noisy clip directly. The original encoder gets a copy after NVIDIA’s RE-USE software cleans it up. The generator uses the average of the two sets of numbers.

For [clips with room echo and noise](https://huggingface.co/Lucasgitguy-co/LvW-Clone/blob/main/evaluation/gate3.json), the original method scored 0.9071 on average. Combining the encoders raised that score to 0.9314. For [simulated phone audio](https://huggingface.co/Lucasgitguy-co/LvW-Clone/blob/d65fdaea4d8e1f9e17205d3bd62d5309c404dc9b/README.md), the average rose from 0.9133 to 0.9255. For noise alone, the corresponding scores were 0.9459 and 0.9461.

[Across all three groups](https://huggingface.co/Lucasgitguy-co/LvW-Clone/blob/d65fdaea4d8e1f9e17205d3bd62d5309c404dc9b/README.md), the combination scored 0.9344 against 0.9221 for the original method. Simply cleaning the recordings with RE-USE before giving them to the original encoder got part of the way there, at 0.9295. Giving it the clean recordings yielded 0.9454.

The [new encoder had failed an earlier test](https://huggingface.co/Lucasgitguy-co/LvW-Clone/blob/d65fdaea4d8e1f9e17205d3bd62d5309c404dc9b/README.md). On a separate set of 99 clips, it scored below the original encoder when used on its own.

The [developer’s write-up](https://huggingface.co/Lucasgitguy-co/LvW-Clone/blob/d65fdaea4d8e1f9e17205d3bd62d5309c404dc9b/README.md) gives scores for simulated calls under “Results” but lists phone audio as untested under “Limits”. How well the method works on recordings of actual calls remains unknown.

The [tests covered only English speech](https://huggingface.co/Lucasgitguy-co/LvW-Clone/blob/d65fdaea4d8e1f9e17205d3bd62d5309c404dc9b/README.md). The developer also reports no listener ratings, so the scores leave open whether someone who knows the speaker would hear a closer likeness.

## Sources

- [Lucasgitguy-co on Hugging Face: LvW-Clone](https://huggingface.co/Lucasgitguy-co/LvW-Clone/blob/d65fdaea4d8e1f9e17205d3bd62d5309c404dc9b/README.md), 1 January 2027
- [Hugging Face: LvW-Clone commit history](https://huggingface.co/Lucasgitguy-co/LvW-Clone/commits/main), 1 January 2027
- [Lucasgitguy-co on Hugging Face: evaluation/gate3.json](https://huggingface.co/Lucasgitguy-co/LvW-Clone/blob/main/evaluation/gate3.json), 1 January 2027
- [Gitguy268 on GitHub: LvW-Clone test recordings](https://github.com/Gitguy268/lvw-clone/blob/3211c52bd487a092afb7a3c2bbd7b66da51aa4af/lvw_clone/encoder_gateset.py), 1 January 2027
- [Gitguy268 on GitHub: LvW-Clone phone simulation](https://github.com/Gitguy268/lvw-clone/blob/3211c52bd487a092afb7a3c2bbd7b66da51aa4af/lvw_clone/encoder_evalset.py), 1 January 2027

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
