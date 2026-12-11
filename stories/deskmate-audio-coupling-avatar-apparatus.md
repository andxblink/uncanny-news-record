# Deskmate gives a commercial voice AI an avatar body for experiments

A research tool drives an avatar from the audio a voice AI plays, so studies can vary the body without changing the AI. It has not yet been tested on users.

Two researchers have published the design of a tool that puts an animated avatar in front of a commercial voice AI without touching the AI itself. The paper, [An Experimental Apparatus for Embodied Conversational AI](https://arxiv.org/abs/2611.30552v1) by Hiroshi Hamada and Lin Gu, was posted to arXiv on 23 November 2026. It describes software called Deskmate and states plainly that the effect of the avatar on people has not yet been evaluated.

## How it works

Deskmate works from the sound the AI service plays. In the browser version, the user shares a tab running a voice mode, and Deskmate analyses that tab's audio. A desktop version embeds the service's page in its own window and captures the audio from there. Because the voice of Gemini in Chrome's side panel does not belong to a tab, the browser version also offers whole-screen sharing with system audio, in which case it picks up every sound the computer plays, notifications and other applications included. According to the [full paper](https://arxiv.org/html/2611.30552v1), the browser version drove the avatar from both ChatGPT's and Grok's voice dialogue in October 2026 with the same code. The authors note that only operation was confirmed and that the quality of mouth movement was not compared across services.

From that audio, the software computes simple signal features such as RMS, peak, transients and the mean amplitude in a voice band the implementation sets at 120 to 4200 Hz. These drive a speaking state, mouth shape and expression. The mouth movement follows loudness, not recognised speech sounds. The same avatar state can be drawn by three interchangeable renderers: a 3D VRM model, a 2D Live2D model or plain CSS.

The paper stresses what Deskmate does not collect. It uses no microphone, speech recognition or transcription, so it acquires neither the user's voice nor the conversation's content, and it stores no conversation records automatically. The authors add that conversation records still remain with the voice AI provider. The server edition for online experiments does collect usage data: participant ID, condition, usage time per stage, the AI's speaking time and number of utterances, questionnaire responses, browser type and timestamped events such as the start and end of each utterance.

## Why researchers want it

The authors frame the tool around open questions: whether people attribute a mind to an AI that has a body, whether closeness grows with continued use, and whether people start to treat the AI as a social other rather than a tool. Building a research chatbot gives control but differs from the services people actually use. Using a commercial service as it is leaves no way to change only the body. Deskmate is meant to sit between those options. In an experiment, participants could be randomly assigned to a screen with a moving avatar or one with none, while the same AI answers behind both.

The paper is candid about what such a design measures. Because the conversation is not held fixed, an avatar that changes how a participant speaks will also change the AI's replies, so any result is a total effect that includes those knock-on changes. Isolating the effect of the body alone would require fixed content, for example recorded audio played to everyone. Results also depend on the version of the commercial service at the time of a study.

## Status

The authors write that no user study has been conducted and that a specific experimental design will be preregistered separately. A server edition for online experiments is described as a prototype without authentication or rate limiting. A [beta demo](https://hiroshihamada.github.io/deskmate-web-beta/) of the browser version is public with a single VRM model; the full version is available from the author on request for research use only.

For research on how people judge synthetic partners, the contribution is a method rather than a finding: a way to test whether giving a familiar AI voice a body changes how people perceive and treat it.

## Sources

- [arXiv: An Experimental Apparatus for Embodied Conversational AI: A Simple Implementation Coupling a Commercial Voice AI with an Avatar](https://arxiv.org/abs/2611.30552v1), 23 November 2026
- [arXiv: full text (HTML)](https://arxiv.org/html/2611.30552v1), 23 November 2026
- [Hiroshi Hamada: Deskmate beta demo](https://hiroshihamada.github.io/deskmate-web-beta/), 2026

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
