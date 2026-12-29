# Ant Group's Duo 1.2 avatar is built to keep listening while it talks

The video avatar Duo 1.2 can be downloaded. Its licence excludes the EU, UK, South Korea and USA, and the published test covers version 1.

Interrupt someone on a video call with "wait, really?" and they may stop, or answer you mid-sentence. Duo, a talking video avatar, is built for moments like that. Its makers say it [keeps taking in sound and picture from the other person while it responds](https://github.com/inclusionAI/Duo). It is meant to handle interruptions rather than wait until its own sentence is over.

Duo comes from [inclusionAI, part of Ant Group](https://huggingface.co/inclusionAI). The makers [scheduled the release](https://github.com/inclusionAI/Duo) of the downloadable files of version 1.2 for 28 December 2026.

## Not licensed for the EU, UK, South Korea or USA

The [licence of the model files](https://huggingface.co/inclusionAI/Duo-1.2-distill/blob/main/LICENSE) does not cover the European Union, the United Kingdom, South Korea or the United States. That includes the videos: material made with Duo may not be used or shown there under this licence. The terms come from MiniMax, whose video model [was the starting point](https://huggingface.co/inclusionAI/Duo-1.2-distill) for the part of Duo that generates picture and sound. People in those places can ask MiniMax for a separate licence.

## What went online when

This is not an all-new release. A 1.2 base model was [uploaded on 13 November](https://huggingface.co/inclusionAI/Duo-1.2-causal-base/commits/main), and on 28 December parts of it were replaced and others added. A [version that needs fewer computing steps](https://huggingface.co/inclusionAI/Duo-1.2-distill/commits/main) and a [compressed one](https://huggingface.co/inclusionAI/Duo-1.2-distill-quant/commits/main) were uploaded on 27 December, with small fixes the next day.

## Three hours, four frames

The makers say Duo 1.2 can generate video without a time limit and without losing visual detail. As evidence, the [project page](https://github.com/inclusionAI/Duo) shows four still frames from what it calls a single three-hour session, the last stamped 03:00:05. The woman's face and the coast behind her stay consistent, it says.

Stills cannot show movement, sound, how well the avatar listened or what happened between those moments. We found no full recording on the page.

A live call run with the makers' own software does have a limit. The [setup guide](https://github.com/inclusionAI/Duo/blob/inference/vllm-omni-duo/third_party/vllm-omni/apps/duo/README.md) says the service ends a call before a fixed technical limit is passed and tells the user to start a new one. It does not say how long a call can last.

## The test was of version 1

The only test results we found are in the makers' own [technical report](https://arxiv.org/pdf/2611.15131), a preprint from November about version 1. Thirty conversations were replayed and each checked on six points, making 180 checks, and 168 were passed.

Duo passed every check for language, clear speech and a stable appearance. It did worst on content: only 22 of 30 replies were judged to fit the other person's words and camera picture. In one miss, someone sitting indoors said it had started raining just as they unlocked a shared bike. Duo missed that this was a complaint and advised waiting to ride.

The report calls this a human evaluation, but does not say how many people rated the replies or who they were. It did not ask whether viewers took Duo for a real person. In a separate company test, [26 of 54 callers took a Tavus avatar for human](https://uncanny.news/stories/tavus-griffin-video-call-48-percent/) after a one-minute call in which they expected a human partner.

## Another face from a picture

Users can [give the avatar a new look with a reference image](https://github.com/inclusionAI/Duo/blob/inference/vllm-omni-duo/third_party/vllm-omni/apps/duo/README.md). The setup guide says to use material "you have permission to process". The [licence](https://huggingface.co/inclusionAI/Duo-1.2-distill/blob/main/LICENSE) bans impersonating someone without their consent or a legal right to do so. Anything posted publicly must be clearly marked as machine-generated. These are rules for users. The licence does not show that the software enforces them.

## What is not known

We found no independent test of Duo 1.2 and no study of how people react to it. Nor did we find figures on how often it is used or how many errors occur in long sessions. The base model's page [showed 60,383 downloads for the past month](https://huggingface.co/inclusionAI/Duo-1.2-causal-base) on 28 December, but a download does not show that anyone used it. The version 1 report itself lists staying consistent in long sessions among the things that need more testing.

Other teams are working on avatars that listen as they speak. [BASE](https://uncanny.news/stories/base-full-duplex-avatar-listening-motion/), for example, adds a moving body to existing voice AIs.

## Sources

- [arXiv: Duo: A Reciprocal World Model for Full-Duplex Interaction](https://arxiv.org/abs/2611.15131), 11 November 2026, and [the full report as a PDF](https://arxiv.org/pdf/2611.15131)
- [GitHub: inclusionAI/Duo project page](https://github.com/inclusionAI/Duo), updated 27 December 2026
- [GitHub: Duo setup guide for live use](https://github.com/inclusionAI/Duo/blob/inference/vllm-omni-duo/third_party/vllm-omni/apps/duo/README.md)
- [Hugging Face: MiniMax H3 Community License Agreement, as supplied with Duo 1.2](https://huggingface.co/inclusionAI/Duo-1.2-distill/blob/main/LICENSE), 2 August 2026
- [Hugging Face: Duo-1.2-distill model card](https://huggingface.co/inclusionAI/Duo-1.2-distill), updated 28 December 2026
- [Hugging Face: Duo 1.2 base model page](https://huggingface.co/inclusionAI/Duo-1.2-causal-base), read 28 December 2026
- [Hugging Face: file history of the Duo 1.2 base model](https://huggingface.co/inclusionAI/Duo-1.2-causal-base/commits/main), 12 November to 28 December 2026
- [Hugging Face: file history of the version with fewer computing steps](https://huggingface.co/inclusionAI/Duo-1.2-distill/commits/main), 27 and 28 December 2026
- [Hugging Face: file history of the compressed version](https://huggingface.co/inclusionAI/Duo-1.2-distill-quant/commits/main), 27 and 28 December 2026
- [Hugging Face: inclusionAI](https://huggingface.co/inclusionAI)

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
