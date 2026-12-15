# SenseNova-Realita releases code for a talking digital human that can imitate a reference voice

OpenSenseNova published code for a model that streams a speaking character's video and voice from one image, with a voice cloning mode.

The GitHub organisation OpenSenseNova has made public the code for SenseNova-Realita V1.0, a model that generates a talking digital human: a computer-made character that speaks and moves on screen. It makes the picture and the sound together, as a continuous stream, from one still image of the character. The [project's GitHub page](https://github.com/OpenSenseNova/SenseNova-Realita) dates the public release of the code to 10 December 2026. The model files are on a [Hugging Face model page](https://huggingface.co/sensenova/SenseNova-Realita-V1.0), a site for sharing AI models.

## Three ways to give the character a voice

The project describes three modes. In the first, the model writes both speech and video from text, and the text prompt describes the voice. In the second, a supplied recording sets the words and timing, and the model animates the character to match. In the third, the text sets new lines, and a reference recording "supplies the vocal characteristics", in the words of the [model page](https://huggingface.co/sensenova/SenseNova-Realita-V1.0). That third mode is a form of voice cloning: new speech made to sound like the person in the recording.

A "global prompt" fixes who the character is and where the scene takes place. Separate "motion prompts" tell the character what to do next. According to the [GitHub page](https://github.com/OpenSenseNova/SenseNova-Realita), these motion prompts can change every 17 video frames, about 0.71 seconds at 24 frames per second. The project says the character's look stays consistent for up to 24 hours of continuous video, and shows clips taken at hours 0, 8, 16 and 24 of one run.

## Speed on consumer graphics cards

The default setup runs on four Nvidia Hopper GPUs (graphics processors) on one machine. With LightX2V, a separate tool for faster running, the project reports frame rates above the 24 frames per second needed for live playback on consumer-grade Nvidia GeForce RTX 5090 cards: 27.35 and 27.77 frames per second at 544p with four cards, and 24.78 and 25.34 at 768p with eight. These are the project's own offline benchmarks, not independent tests. A note dated 11 December says the two modes that take recorded audio now also run on a single RTX 5090.

## Consent, licence and limits

Neither the GitHub README nor the model page describes a watermark or a technical consent check. Both put the question on users: the [README](https://github.com/OpenSenseNova/SenseNova-Realita) says the code licence does not establish rights to reference images, audio or demo content, "including permissions for any depicted person's likeness or recorded voice".

The model is built on MiniMax-H3, and the model page says the weights fall under the [MiniMax H3 Community License Agreement](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/LICENSE). Its acceptable use policy forbids using the model "to impersonate another person without that person's consent, authorization, or lawful right to do so", and forbids publishing its output without clearly disclosing that it is machine-generated. Adding an AI-generation identifier to output files is only encouraged. The licence also excludes the European Union, the United Kingdom, South Korea and the United States from its territory.

The project lists its own weak points in its [prompt switching notes](https://github.com/OpenSenseNova/SenseNova-Realita/blob/main/docs/prompt_switching.md). A new motion can fail to appear, arrive late, blend with the old pose, or be replaced by a similar pose. Arms cropped out of the frame or covered by long sleeves make poses harder to produce and to read, and words like "as if holding a sword" often make the model draw the sword.

## Sources

- [GitHub: OpenSenseNova/SenseNova-Realita](https://github.com/OpenSenseNova/SenseNova-Realita), 10 December 2026
- [Hugging Face: SenseNova-Realita V1.0 model page](https://huggingface.co/sensenova/SenseNova-Realita-V1.0), December 2026
- [GitHub: SenseNova-Realita prompt switching notes](https://github.com/OpenSenseNova/SenseNova-Realita/blob/main/docs/prompt_switching.md), December 2026
- [Hugging Face: MiniMax H3 Community License Agreement](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/LICENSE), acceptable use policy revised 2 August 2026

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
