# MoT-Speech compares two ways to clone a voice in Chinese and English

In MoT-Speech’s tests, the faster setting had a higher word error rate in English and a lower character error rate in Chinese.

MoT-Speech [posted code on GitHub on 1 January](https://github.com/MAXGLAXY/MoT-Speech/commit/b672ad10bc10afa4cf921edb6a0a1c52d805b1a2) for cloning voices in Chinese and English. In the [developer’s comparison](https://github.com/MAXGLAXY/MoT-Speech/blob/b672ad10bc10afa4cf921edb6a0a1c52d805b1a2/README.md), the Fast-Tier setting produced audio sooner. Quality-Tier scored slightly higher on a computer test of how closely the clone resembled the original speaker.

The [web interface code](https://github.com/MAXGLAXY/MoT-Speech/blob/b672ad10bc10afa4cf921edb6a0a1c52d805b1a2/webui_mot.py) lists Chinese and English voices to copy. For each, the software looks for a recording of the speaker and a transcript. For people who want to supply their own voice, the design includes a microphone button and an option to upload a recording. The instructions suggest a clip of 3 to 10 seconds.

One box holds the words spoken in the recording. The code calls for an automatic transcript that the user can correct. A separate box takes the new words for the clone to say. The [example already in that box](https://github.com/MAXGLAXY/MoT-Speech/blob/b672ad10bc10afa4cf921edb6a0a1c52d805b1a2/webui_mot.py) opens with a welcome in Chinese and switches to English mid-paragraph.

## What changes with the faster setting

The [developer’s table](https://github.com/MAXGLAXY/MoT-Speech/blob/b672ad10bc10afa4cf921edb6a0a1c52d805b1a2/README.md) describes a test on 200 utterances during development. It lists two times to first audio for each setting. The figures for Fast were 157.3 and 158.3 milliseconds, compared with 215.1 and 216.1 milliseconds for Quality. The table gives no labels to distinguish the two figures in each pair.

To check the words, the [evaluation code](https://github.com/MAXGLAXY/MoT-Speech/blob/b672ad10bc10afa4cf921edb6a0a1c52d805b1a2/tools/eval_phase7_i2_flow.py) has speech recognition software transcribe the synthetic voice. It compares that transcript with the text the voice was supposed to read. In English, the [reported word error rate](https://github.com/MAXGLAXY/MoT-Speech/blob/b672ad10bc10afa4cf921edb6a0a1c52d805b1a2/README.md) rose from 3.31% on Quality to 3.74% on Fast. In Chinese, the test counts individual characters. The error rate there fell from 4.00% to 3.96%.

A voice could get every word right and still sound like somebody else. The project’s [WavLM scoring code](https://github.com/MAXGLAXY/MoT-Speech/blob/b672ad10bc10afa4cf921edb6a0a1c52d805b1a2/tools/eval_stage0_wavlm_sim.py) compares features it extracts from the generated speech with those from the original clip. The [two WavLM similarity scores](https://github.com/MAXGLAXY/MoT-Speech/blob/b672ad10bc10afa4cf921edb6a0a1c52d805b1a2/README.md) were 0.6875 and 0.6132 for Quality, against 0.6831 and 0.6107 for Fast. The developer reports no listening test in that comparison. It leaves open whether people familiar with the speaker could hear a difference between the settings.

The [setup instructions](https://github.com/MAXGLAXY/MoT-Speech/blob/b672ad10bc10afa4cf921edb6a0a1c52d805b1a2/README.md) also assume the user has files containing what the models learned during training. The instructions list locations outside the code folder and give no download links for the Fast and Quality model files. The [interface code calls for both at startup](https://github.com/MAXGLAXY/MoT-Speech/blob/b672ad10bc10afa4cf921edb6a0a1c52d805b1a2/webui_mot.py). Neither model file is in the [1 January upload](https://github.com/MAXGLAXY/MoT-Speech/commit/b672ad10bc10afa4cf921edb6a0a1c52d805b1a2).

## Sources

- [MAXGLAXY on GitHub: Initial MoT-Speech commit](https://github.com/MAXGLAXY/MoT-Speech/commit/b672ad10bc10afa4cf921edb6a0a1c52d805b1a2), 1 January 2027
- [MoT-Speech: Developer’s comparison and setup instructions](https://github.com/MAXGLAXY/MoT-Speech/blob/b672ad10bc10afa4cf921edb6a0a1c52d805b1a2/README.md), 1 January 2027
- [MoT-Speech: Web interface code](https://github.com/MAXGLAXY/MoT-Speech/blob/b672ad10bc10afa4cf921edb6a0a1c52d805b1a2/webui_mot.py), 1 January 2027
- [MoT-Speech: Chinese and English evaluation code](https://github.com/MAXGLAXY/MoT-Speech/blob/b672ad10bc10afa4cf921edb6a0a1c52d805b1a2/tools/eval_phase7_i2_flow.py), 1 January 2027
- [MoT-Speech: WavLM voice similarity code](https://github.com/MAXGLAXY/MoT-Speech/blob/b672ad10bc10afa4cf921edb6a0a1c52d805b1a2/tools/eval_stage0_wavlm_sim.py), 1 January 2027

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
