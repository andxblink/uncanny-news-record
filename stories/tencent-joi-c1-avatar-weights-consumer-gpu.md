# Tencent says its talking avatar runs on a home PC with one gaming graphics card

Joi C1-Avatar turns one portrait and a voice recording into video on a home PC, the company says. Its licence excludes the EU, UK, South Korea and USA.

One portrait and one voice recording are enough for a moving, speaking face, and Tencent says a home computer can make the video live, without a company's online service. It has put the software for this, Joi C1-Avatar, online for download.

The [model card](https://huggingface.co/tencent/Joi-C1-Avatar), Tencent's description of the download, asks for an Nvidia RTX 4090 graphics card, or one from the RTX 50 series with at least 16 gigabytes of its own memory. Tencent calls these consumer cards, and they are sold for gaming PCs. Portraits, recordings and finished videos are [stored on the user's machine](https://github.com/Tencent/Joi-C1-Avatar/blob/main/SECURITY.md), but an optional helper for spoken chat also sends data out.

## What went online when

The news site AI Matter [dates the release to 22 December](https://aimatter.in/2026/12/30/tencent-says-its-downloadable-avatar-model-runs-on-one/). The file histories show that only near-empty pages were created that day. The [program code](https://github.com/Tencent/Joi-C1-Avatar/commits/e0fb94ddf7d10cf0dc8e81a8b6dde17d1a889acb) followed on 28 December and the [trained model itself](https://huggingface.co/tencent/Joi-C1-Avatar/commits/main) on 29 December.

## A face, not a conversation partner

The download animates speech that comes from a recording or from other software. Tencent's own conversation model is [promised in its paper](https://arxiv.org/abs/2612.35768v2), but we did not find it online on 30 December. An [optional helper program](https://github.com/Tencent/Joi-C1-Avatar/blob/main/assistant/README_en.md) can connect the face to DeepSeek's AI for spoken chat. Once a key for that company's online service is set, [uploading a portrait to the helper](https://github.com/Tencent/Joi-C1-Avatar/blob/main/assistant/avatar_lite/app.py) [also sends a copy to DeepSeek](https://github.com/Tencent/Joi-C1-Avatar/blob/main/assistant/avatar_lite/deepseek.py), to have the picture described.

For ordinary chat, DeepSeek receives [the transcript](https://github.com/Tencent/Joi-C1-Avatar/blob/e0fb94ddf7d10cf0dc8e81a8b6dde17d1a889acb/assistant/avatar_lite/front_desk.py) even when the PC transcribes the speech. If the PC's speech recogniser isn't ready, the [voice plug-in](https://github.com/Tencent/Joi-C1-Avatar/blob/e0fb94ddf7d10cf0dc8e81a8b6dde17d1a889acb/assistant/avatar_lite/dsh_bridge.py) sends [the recording to DeepSeek](https://github.com/Tencent/Joi-C1-Avatar/blob/e0fb94ddf7d10cf0dc8e81a8b6dde17d1a889acb/assistant/avatar_lite/deepseek.py) even in local mode. Only automatic mode retries online if the recogniser reports an error. An empty local transcript ends the turn without a retry. Remote mode and the [standalone helper](https://github.com/Tencent/Joi-C1-Avatar/blob/e0fb94ddf7d10cf0dc8e81a8b6dde17d1a889acb/assistant/avatar_lite/dialog.py) send the recording straight to DeepSeek.

A "Standard" version for data-centre graphics cards, with a 720p picture, and a cloud service are [marked "Coming soon"](https://huggingface.co/tencent/Joi-C1-Avatar).

## Speed and picture quality

The model card gives a speed of [29 frames per second](https://huggingface.co/tencent/Joi-C1-Avatar), the paper [25 on one RTX 4090](https://arxiv.org/abs/2612.35768v2). Tencent calls both results "540p". Its [RTX 4090 preset for about 29 frames per second](https://github.com/Tencent/Joi-C1-Avatar/blob/e0fb94ddf7d10cf0dc8e81a8b6dde17d1a889acb/configs/presets/rtx4090_540p_rect.json) lists 960×528 pixels for horizontal video, 528×960 for vertical and 528×528 for square. The [31 December guide](https://github.com/Tencent/Joi-C1-Avatar/blob/e0fb94ddf7d10cf0dc8e81a8b6dde17d1a889acb/docs/configs.md) lists this as an alternative to the 720×720 default for the RTX 4090. The [paper](https://arxiv.org/pdf/2612.35768v2) gives no exact dimensions for its test.

The developers who added Joi to LocAvatar [published their own RTX 4090 timings](https://github.com/locraftapp/locavatar/blob/9ae740446d8381e619f726b25ac87f9416e33c2b/docs/JOI_AVATAR.md) on 31 December. Their [test script](https://github.com/locraftapp/locavatar/blob/9ae740446d8381e619f726b25ac87f9416e33c2b/benchmarks/official/run_joi_tiers_compare.py) [runs Tencent's program](https://github.com/locraftapp/locavatar/blob/9ae740446d8381e619f726b25ac87f9416e33c2b/engines/nvidia/joi/run_joi_turbo.py) at the 540p setting. They reported 26.88 to 26.97 frames per second for three 960×528 clips with speech or singing and 43.40 to 43.80 for three 528×528 clips without speech. These figures measure speed. They give no score for how lifelike the face looks.

The [paper](https://arxiv.org/pdf/2612.35768v2), a preprint, also compares quality. Joi's conversation scores come from a bigger setup with two data-centre graphics cards, not from the home version. In the conversation test, Tencent's average over five measures was 84.20 for Joi, 86.45 for Vidu S3-Avatar and 86.65 for Tavus CVI Full. Joi passes Tavus only through five bonus points for accepting custom faces, and stays behind Vidu.

Tencent itself scored Joi, and Vidu on four of the five measures. The Tavus figures come from a public ranking. The paper says scores from different test runs serve "for summary comparison only". We found no number of test clips for this comparison and no test in which people judged the videos.

In a [31 December revision](https://arxiv.org/abs/2612.35768v3), Tencent added [Joi-LiveBench](https://arxiv.org/html/2612.35768v3), a separate test with 45 three-minute scripts, 41 in Chinese. Some characters were animals. An AI model judged selected frames, with audio used to check timing. Tencent reported no viewer ratings or results for the home PC version in this test.

In [Tencent's results](https://arxiv.org/html/2612.35768v3), Joi C1 averaged 82.03 out of 100 across six measures, Vidu S3 80.87 and Vidu S2 73.50. Joi trailed both rivals on following instructions but led on making changes last. In one scene, Joi's character returned in a red jacket and kept it on.

## What the licence forbids

The main model builds on MiniMax's video model H3 and carries [MiniMax's licence](https://huggingface.co/tencent/Joi-C1-Avatar/blob/main/LICENSE). It excludes "the European Union, the United Kingdom, the Republic of Korea and the United States of America". Users may not "use, reproduce, modify, distribute, or display" the model "or any of their Outputs" there, so the finished videos are covered too. [Ant Group's Duo 1.2](https://uncanny.news/stories/ant-duo-1-2-avatar-listens-while-speaking/), another downloadable avatar, has the same exclusions.

The licence also bans using it "to impersonate another person without that person's consent, authorization, or lawful right to do so". Nor may content be spread publicly "without clearly and prominently disclosing" that it is machine-generated. Tencent's card adds: "Use portraits and speech with permission and clearly label generated media."

These are rules that users accept. In the card, code and paper we found no mention of a consent check or a visible watermark. The code does [write a note into the video file's data](https://github.com/Tencent/Joi-C1-Avatar/blob/main/scripts/run_realtime_loop.py): "AI-generated video | Joi Avatar | Powered by MiniMax H3". It is not part of the picture, so someone simply watching would not see it.

## What is not known

It is unclear how many people have the model. On 30 December its page said [downloads "are not tracked"](https://huggingface.co/tencent/Joi-C1-Avatar).

## Sources

- [Hugging Face: Joi C1-Avatar model card](https://huggingface.co/tencent/Joi-C1-Avatar), read 30 December 2026
- [Hugging Face: file history of Joi C1-Avatar](https://huggingface.co/tencent/Joi-C1-Avatar/commits/main), 22 to 30 December 2026
- [Hugging Face: MiniMax H3 Community License Agreement, as supplied with Joi C1-Avatar](https://huggingface.co/tencent/Joi-C1-Avatar/blob/main/LICENSE), 2 August 2026
- [GitHub: history of the Joi C1-Avatar code](https://github.com/Tencent/Joi-C1-Avatar/commits/e0fb94ddf7d10cf0dc8e81a8b6dde17d1a889acb), 22 to 31 December 2026
- [GitHub: Joi C1-Avatar security policy](https://github.com/Tencent/Joi-C1-Avatar/blob/main/SECURITY.md), read 30 December 2026
- [GitHub: guide to the optional voice assistant](https://github.com/Tencent/Joi-C1-Avatar/blob/main/assistant/README_en.md), read 30 December 2026
- [GitHub: helper code that contacts DeepSeek](https://github.com/Tencent/Joi-C1-Avatar/blob/main/assistant/avatar_lite/deepseek.py) and [helper code that handles uploads and speech](https://github.com/Tencent/Joi-C1-Avatar/blob/main/assistant/avatar_lite/app.py), read 30 December 2026
- [GitHub: voice plug-in](https://github.com/Tencent/Joi-C1-Avatar/blob/e0fb94ddf7d10cf0dc8e81a8b6dde17d1a889acb/assistant/avatar_lite/dsh_bridge.py), [chat messages](https://github.com/Tencent/Joi-C1-Avatar/blob/e0fb94ddf7d10cf0dc8e81a8b6dde17d1a889acb/assistant/avatar_lite/front_desk.py), [audio sent to DeepSeek](https://github.com/Tencent/Joi-C1-Avatar/blob/e0fb94ddf7d10cf0dc8e81a8b6dde17d1a889acb/assistant/avatar_lite/deepseek.py) and [standalone helper](https://github.com/Tencent/Joi-C1-Avatar/blob/e0fb94ddf7d10cf0dc8e81a8b6dde17d1a889acb/assistant/avatar_lite/dialog.py), 31 December 2026
- [GitHub: RTX 4090 preset labelled 540p](https://github.com/Tencent/Joi-C1-Avatar/blob/e0fb94ddf7d10cf0dc8e81a8b6dde17d1a889acb/configs/presets/rtx4090_540p_rect.json) and [guide to graphics card settings](https://github.com/Tencent/Joi-C1-Avatar/blob/e0fb94ddf7d10cf0dc8e81a8b6dde17d1a889acb/docs/configs.md), 31 December 2026
- [LocAvatar: Joi C1-Avatar Turbo test results](https://github.com/locraftapp/locavatar/blob/9ae740446d8381e619f726b25ac87f9416e33c2b/docs/JOI_AVATAR.md), [test cases](https://github.com/locraftapp/locavatar/blob/9ae740446d8381e619f726b25ac87f9416e33c2b/benchmarks/official/run_joi_tiers_compare.py) and [code that runs Joi](https://github.com/locraftapp/locavatar/blob/9ae740446d8381e619f726b25ac87f9416e33c2b/engines/nvidia/joi/run_joi_turbo.py), 31 December 2026
- [GitHub: code that writes the video file](https://github.com/Tencent/Joi-C1-Avatar/blob/main/scripts/run_realtime_loop.py), read 30 December 2026
- [arXiv: Joi C1: Real-Time Causal Streaming Avatar Generation and Full-Duplex Interactive Intelligence](https://arxiv.org/abs/2612.35768v2), version 2, 28 December 2026, and [the full paper as a PDF](https://arxiv.org/pdf/2612.35768v2)
- [arXiv: Joi C1, version 3](https://arxiv.org/abs/2612.35768v3), 31 December 2026, [Joi-LiveBench, section 7.2, Table 7 and Figure 20](https://arxiv.org/html/2612.35768v3)
- [AI Matter: Tencent says its downloadable avatar model runs on one RTX 4090](https://aimatter.in/2026/12/30/tencent-says-its-downloadable-avatar-model-runs-on-one/), 30 December 2026

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
