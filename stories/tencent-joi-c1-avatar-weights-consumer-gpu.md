# Tencent says its talking avatar runs on a home PC with one gaming graphics card

Joi C1-Avatar turns one portrait and a voice recording into video on a home PC, the company says. Its licence excludes the EU, UK, South Korea and USA.

One portrait and one voice recording are enough for a moving, speaking face, and Tencent says a home computer can make the video live, without a company's online service. It has put the software for this, Joi C1-Avatar, online for download.

The [model card](https://huggingface.co/tencent/Joi-C1-Avatar), Tencent's description of the download, asks for an Nvidia RTX 4090 graphics card, or one from the RTX 50 series with at least 16 gigabytes of its own memory. Tencent calls these consumer cards, and they are sold for gaming PCs. Portraits, recordings and finished videos are [stored on the user's machine](https://github.com/Tencent/Joi-C1-Avatar/blob/main/SECURITY.md), but an optional helper for spoken chat also sends data out.

## What went online when

The news site AI Matter [dates the release to 22 December](https://aimatter.in/2026/12/30/tencent-says-its-downloadable-avatar-model-runs-on-one/). The file histories show that only near-empty pages were created that day. The [program code](https://github.com/Tencent/Joi-C1-Avatar/commits/main) followed on 28 December and the [trained model itself](https://huggingface.co/tencent/Joi-C1-Avatar/commits/main) on 29 December.

## A face, not a conversation partner

The download animates speech that comes from a recording or from other software. Tencent's own conversation model is [promised in its paper](https://arxiv.org/abs/2612.35768v2), but we did not find it online on 30 December. An [optional helper program](https://github.com/Tencent/Joi-C1-Avatar/blob/main/assistant/README_en.md) can connect the face to DeepSeek's AI for spoken chat. Once a key for that company's online service is set, uploading a portrait to the helper [also sends a copy to DeepSeek](https://github.com/Tencent/Joi-C1-Avatar/blob/main/assistant/avatar_lite/deepseek.py), to have the picture described. What the user says goes to DeepSeek as text, and [as a sound recording](https://github.com/Tencent/Joi-C1-Avatar/blob/main/assistant/avatar_lite/app.py) when it is not recognised on the user's own machine.

A "Standard" version for data-centre graphics cards, with a 720p picture, and a cloud service are [marked "Coming soon"](https://huggingface.co/tencent/Joi-C1-Avatar).

## Tencent's own numbers

The model card gives a speed of [29 frames per second](https://huggingface.co/tencent/Joi-C1-Avatar), the paper [25 on one RTX 4090](https://arxiv.org/abs/2612.35768v2). Both figures are Tencent's, for a 540p picture, which has half as many lines as Full HD.

The [paper](https://arxiv.org/pdf/2612.35768v2), a preprint, also compares quality. Joi's scores come from a bigger setup with two data-centre graphics cards, not from the home version. In the conversation test, Tencent's average over five measures was 84.20 for Joi, 86.45 for Vidu S3-Avatar and 86.65 for Tavus CVI Full. Joi passes Tavus only through five bonus points for accepting custom faces, and stays behind Vidu.

Tencent itself scored Joi, and Vidu on four of the five measures. The Tavus figures come from a public ranking. The paper says scores from different test runs serve "for summary comparison only". We found no number of test clips for this comparison and no test in which people judged the videos.

## What the licence forbids

The main model builds on MiniMax's video model H3 and carries [MiniMax's licence](https://huggingface.co/tencent/Joi-C1-Avatar/blob/main/LICENSE). It excludes "the European Union, the United Kingdom, the Republic of Korea and the United States of America". Users may not "use, reproduce, modify, distribute, or display" the model "or any of their Outputs" there, so the finished videos are covered too. [Ant Group's Duo 1.2](https://uncanny.news/stories/ant-duo-1-2-avatar-listens-while-speaking/), another downloadable avatar, has the same exclusions.

The licence also bans using it "to impersonate another person without that person's consent, authorization, or lawful right to do so". Nor may content be spread publicly "without clearly and prominently disclosing" that it is machine-generated. Tencent's card adds: "Use portraits and speech with permission and clearly label generated media."

These are rules that users accept. In the card, code and paper we found no mention of a consent check or a visible watermark. The code does [write a note into the video file's data](https://github.com/Tencent/Joi-C1-Avatar/blob/main/scripts/run_realtime_loop.py): "AI-generated video | Joi Avatar | Powered by MiniMax H3". It is not part of the picture, so someone simply watching would not see it.

## What is not known

We found no independent test of the speed or quality. How many people have the model is also open: on 30 December its page said [downloads "are not tracked"](https://huggingface.co/tencent/Joi-C1-Avatar).

## Sources

- [Hugging Face: Joi C1-Avatar model card](https://huggingface.co/tencent/Joi-C1-Avatar), read 30 December 2026
- [Hugging Face: file history of Joi C1-Avatar](https://huggingface.co/tencent/Joi-C1-Avatar/commits/main), 22 to 30 December 2026
- [Hugging Face: MiniMax H3 Community License Agreement, as supplied with Joi C1-Avatar](https://huggingface.co/tencent/Joi-C1-Avatar/blob/main/LICENSE), 2 August 2026
- [GitHub: history of the Joi C1-Avatar code](https://github.com/Tencent/Joi-C1-Avatar/commits/main), 22 to 30 December 2026
- [GitHub: Joi C1-Avatar security policy](https://github.com/Tencent/Joi-C1-Avatar/blob/main/SECURITY.md), read 30 December 2026
- [GitHub: guide to the optional voice assistant](https://github.com/Tencent/Joi-C1-Avatar/blob/main/assistant/README_en.md), read 30 December 2026
- [GitHub: helper code that contacts DeepSeek](https://github.com/Tencent/Joi-C1-Avatar/blob/main/assistant/avatar_lite/deepseek.py) and [helper code that handles uploads and speech](https://github.com/Tencent/Joi-C1-Avatar/blob/main/assistant/avatar_lite/app.py), read 30 December 2026
- [GitHub: code that writes the video file](https://github.com/Tencent/Joi-C1-Avatar/blob/main/scripts/run_realtime_loop.py), read 30 December 2026
- [arXiv: Joi C1: Real-Time Causal Streaming Avatar Generation and Full-Duplex Interactive Intelligence](https://arxiv.org/abs/2612.35768v2), version 2, 28 December 2026, and [the full paper as a PDF](https://arxiv.org/pdf/2612.35768v2)
- [AI Matter: Tencent says its downloadable avatar model runs on one RTX 4090](https://aimatter.in/2026/12/30/tencent-says-its-downloadable-avatar-model-runs-on-one/), 30 December 2026

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
