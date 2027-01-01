# MAYA’s avatars use the same video for listening and sitting idle

The Windows companion switches to a separate clip when it speaks. Its listening loop can play even when the microphone is off.

Koushik Pulluri [released MAYA for Windows on 1 January](https://github.com/koushikpulluri/MAYA-AI-Companion/releases/tag/v1.0.0). Each of the AI companion’s [two video avatars](https://github.com/koushikpulluri/MAYA-AI-Companion/blob/966ca2b7f4fcfad13b6cf7aa479a378236c7b761/README.md) has a silent clip for listening and another for speaking. Even before a conversation starts, the [video player](https://github.com/koushikpulluri/MAYA-AI-Companion/blob/966ca2b7f4fcfad13b6cf7aa479a378236c7b761/src/renderer/VideoAvatar.tsx) can show the character listening.

A glance at the character alone won’t tell you whether the microphone is on. The [voice controls](https://github.com/koushikpulluri/MAYA-AI-Companion/blob/966ca2b7f4fcfad13b6cf7aa479a378236c7b761/src/renderer/Voice.tsx) start in an idle state. The [desktop window](https://github.com/koushikpulluri/MAYA-AI-Companion/blob/966ca2b7f4fcfad13b6cf7aa479a378236c7b761/src/renderer/main.tsx) can say “Mic off” while the avatar plays exactly the same loop it uses when MAYA is ready to hear a question.

## What makes the picture change

When MAYA opens the microphone for a voice conversation, the [audio code](https://github.com/koushikpulluri/MAYA-AI-Companion/blob/966ca2b7f4fcfad13b6cf7aa479a378236c7b761/src/renderer/exchange.ts) can mark the session as “Listening” without waiting for the user to say anything. The [animation code](https://github.com/koushikpulluri/MAYA-AI-Companion/blob/966ca2b7f4fcfad13b6cf7aa479a378236c7b761/src/renderer/motion.ts) gives speaking priority. For the “Working” state, the first avatar has a third clip. The [second avatar](https://github.com/koushikpulluri/MAYA-AI-Companion/blob/966ca2b7f4fcfad13b6cf7aa479a378236c7b761/src/renderer/VideoAvatar.tsx) reuses its listening video.

MAYA checks each short stretch of [reply audio](https://github.com/koushikpulluri/MAYA-AI-Companion/blob/966ca2b7f4fcfad13b6cf7aa479a378236c7b761/src/renderer/exchange.ts) before playing it. If even one sample rises above a low volume threshold, the program counts the whole stretch as speech. That can trigger the switch to “Speaking”. MAYA also sets that status when it calls on the computer’s own synthetic voice as a backup.

The [player](https://github.com/koushikpulluri/MAYA-AI-Companion/blob/966ca2b7f4fcfad13b6cf7aa479a378236c7b761/src/renderer/VideoAvatar.tsx) starts the new clip at the beginning, briefly blends the two pictures and repeats the video if the reply runs long enough. Two different answers can therefore open with the same mouth movement. The [code that picks the clip](https://github.com/koushikpulluri/MAYA-AI-Companion/blob/966ca2b7f4fcfad13b6cf7aa479a378236c7b761/src/renderer/motion.ts) has no instructions for shaping the lips to form individual sounds.

## From robot mascots to an orange sweater

GitHub lists 08:49 UTC on 1 January for Pulluri’s [first upload of the Windows source beta, version 8.7.1](https://github.com/koushikpulluri/MAYA-AI-Companion/commit/c5c57ca4d2c6a561257bcae5c08a11eda3907dbd). Its instructions told users how to build the app themselves. It came with two robot mascots and left out the developer’s earlier personal avatar videos.

At 11:51 UTC, a [change to the project page](https://github.com/koushikpulluri/MAYA-AI-Companion/commit/0225ba41143b14d5080d74a0440b70ee0267f382) introduced a [screenshot of an illustrated woman in an orange sweater](https://github.com/koushikpulluri/MAYA-AI-Companion/blob/0225ba41143b14d5080d74a0440b70ee0267f382/README.md). The caption explained that the picture showed the original desktop. The public beta still used different characters.

For [version 1.0.0](https://github.com/koushikpulluri/MAYA-AI-Companion/commit/966ca2b7f4fcfad13b6cf7aa479a378236c7b761), Pulluri restored the five original animations as silent video files. The [Windows release at 12:40 UTC](https://github.com/koushikpulluri/MAYA-AI-Companion/releases/tag/v1.0.0) included an installer and made the character in the orange sweater the default for new profiles. The [setup guide](https://github.com/koushikpulluri/MAYA-AI-Companion/blob/966ca2b7f4fcfad13b6cf7aa479a378236c7b761/README.md) says users can explore the planner offline, but need their own access key for the Gemini service to talk to MAYA online.

Pulluri [reports testing voice and avatar switching](https://github.com/koushikpulluri/MAYA-AI-Companion/blob/966ca2b7f4fcfad13b6cf7aa479a378236c7b761/README.md) on a trial build. Uncanny inspected the source files and videos without running the app. How closely the lips match any given reply and how natural the exchange looks to a viewer remain open questions.

## Sources

- [MAYA on GitHub: Windows source beta 8.7.1](https://github.com/koushikpulluri/MAYA-AI-Companion/commit/c5c57ca4d2c6a561257bcae5c08a11eda3907dbd), 1 January 2027
- [MAYA on GitHub: MAYA v1.0.0 for Windows x64](https://github.com/koushikpulluri/MAYA-AI-Companion/releases/tag/v1.0.0), 1 January 2027
- [MAYA on GitHub: Windows release features and testing notes](https://github.com/koushikpulluri/MAYA-AI-Companion/blob/966ca2b7f4fcfad13b6cf7aa479a378236c7b761/README.md), 1 January 2027
- [MAYA on GitHub: Change to the desktop screenshot](https://github.com/koushikpulluri/MAYA-AI-Companion/commit/0225ba41143b14d5080d74a0440b70ee0267f382), 1 January 2027
- [MAYA on GitHub: The original desktop in the beta README](https://github.com/koushikpulluri/MAYA-AI-Companion/blob/0225ba41143b14d5080d74a0440b70ee0267f382/README.md), 1 January 2027
- [MAYA on GitHub: Windows release and restored animations](https://github.com/koushikpulluri/MAYA-AI-Companion/commit/966ca2b7f4fcfad13b6cf7aa479a378236c7b761), 1 January 2027
- [MAYA on GitHub: Desktop controls and avatar selection](https://github.com/koushikpulluri/MAYA-AI-Companion/blob/966ca2b7f4fcfad13b6cf7aa479a378236c7b761/src/renderer/main.tsx), 1 January 2027
- [MAYA on GitHub: Voice session and microphone status](https://github.com/koushikpulluri/MAYA-AI-Companion/blob/966ca2b7f4fcfad13b6cf7aa479a378236c7b761/src/renderer/Voice.tsx), 1 January 2027
- [MAYA on GitHub: How MAYA selects a motion](https://github.com/koushikpulluri/MAYA-AI-Companion/blob/966ca2b7f4fcfad13b6cf7aa479a378236c7b761/src/renderer/motion.ts), 1 January 2027
- [MAYA on GitHub: Video playback and transitions](https://github.com/koushikpulluri/MAYA-AI-Companion/blob/966ca2b7f4fcfad13b6cf7aa479a378236c7b761/src/renderer/VideoAvatar.tsx), 1 January 2027
- [MAYA on GitHub: Microphone input and reply audio](https://github.com/koushikpulluri/MAYA-AI-Companion/blob/966ca2b7f4fcfad13b6cf7aa479a378236c7b761/src/renderer/exchange.ts), 1 January 2027

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
