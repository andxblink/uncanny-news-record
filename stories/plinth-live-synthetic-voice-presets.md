# SC117 publishes eight synthetic voices and reserves two for Plinth

SC117 reserves Qingling and Xiyin for Plinth, and its licence gives no blanket permission to reuse the other six voices.

SC117 [published eight synthetic voices](https://huggingface.co/SC117/Plinth-Live-Voices/commits/main) for Plinth Live on 1 January. Two of them come with names and a restriction. The [licence for the files](https://huggingface.co/SC117/Plinth-Live-Voices/blob/main/LICENSE) identifies Qingling and Xiyin as SC117 characters and reserves their voices for use in Plinth.

Plinth Live lets people talk to an AI running on their own computer. Even someone without a microphone can type a question and hear the answer spoken aloud, according to [Plinth’s release notes](https://github.com/sc117-labs/plinth/releases/tag/v0.2.8).

The [English list of voices](https://huggingface.co/SC117/Plinth-Live-Voices) offers two ways to think about who is answering. Six labels describe how the reply might sound. They are Lively, Warm, Composed, Calm, Bright and Neutral. The other two read like character introductions. Qingling has the title “Captain” and Xiyin appears alongside “Night Flight”.

In its [description of the collection](https://huggingface.co/SC117/Plinth-Live-Voices), SC117 says it made the voice samples with a speech generator called Qwen3-TTS VoiceDesign. The publisher says it neither recorded nor cloned a real person’s voice to make the clips. That account of how it made them leaves open whether a listener might hear a resemblance to someone they know.

## What comes with a voice

The [file list](https://huggingface.co/SC117/Plinth-Live-Voices/blob/main/voices.json) pairs each audio clip with a second file called a cache. It holds data the speech software has already prepared from that clip. [SC117 explains](https://huggingface.co/SC117/Plinth-Live-Voices) that the software gets the matching audio example at the start of a conversation. The usual built-in voice sits outside this collection.

The [licence](https://huggingface.co/SC117/Plinth-Live-Voices/blob/main/LICENSE) bars people from using Qingling or Xiyin to impersonate anyone real or to suggest an endorsement by SC117 or a third party. It gives no general permission to reuse the other six voices elsewhere. It says the licences for the underlying tools and models still apply to those components.

## Choosing a voice before a call

Plinth [released version 0.2.8](https://github.com/sc117-labs/plinth/releases/tag/v0.2.8) on 31 December with Live in beta. [Version 0.2.9](https://github.com/sc117-labs/plinth/releases/tag/v0.2.9), released on 1 January, added a choice of eight voices in Live settings. The built-in voice remains the default and needs no separate voice download.

When a caller first chooses a preset, [Plinth downloads that voice](https://github.com/sc117-labs/plinth/blob/v0.2.9/crates/plinth-desktop/ui/js/live/call.js) if it is missing. The [release notes](https://github.com/sc117-labs/plinth/releases/tag/v0.2.9) put the download at about 194 to 303 MB per voice. Plinth checks the files before the call starts. Switching to a preset requires a drive that supports hard links, a way to give the same file a second name without copying it.

If the caller picks a different voice, [Plinth restarts the speech software](https://github.com/sc117-labs/plinth/pull/823) as the next call begins. The [voice selector](https://github.com/sc117-labs/plinth/releases/tag/v0.2.9) is disabled while Live starts up and throughout a call, even if the caller [leaves the Live page](https://github.com/sc117-labs/plinth/releases/tag/v0.2.8).

Plinth says [its checks of this release](https://github.com/sc117-labs/plinth/releases/tag/v0.2.9) did not include switching voices on a real graphics card or downloading voices over a live network.

## Sources

- [SC117: Plinth Live Voices commit history](https://huggingface.co/SC117/Plinth-Live-Voices/commits/main), 1 January 2027
- [SC117 Labs: Plinth Live Voices licence](https://huggingface.co/SC117/Plinth-Live-Voices/blob/main/LICENSE), 1 January 2027
- [Plinth: Plinth 0.2.8 release notes](https://github.com/sc117-labs/plinth/releases/tag/v0.2.8), 31 December 2026
- [SC117: Plinth Live Voices](https://huggingface.co/SC117/Plinth-Live-Voices), 1 January 2027
- [SC117: voices.json](https://huggingface.co/SC117/Plinth-Live-Voices/blob/main/voices.json), 1 January 2027
- [Plinth: Preset voices for Live, pull request 823](https://github.com/sc117-labs/plinth/pull/823), 1 January 2027
- [Plinth: Plinth 0.2.9 release notes](https://github.com/sc117-labs/plinth/releases/tag/v0.2.9), 1 January 2027
- [Plinth: Live call code in version 0.2.9](https://github.com/sc117-labs/plinth/blob/v0.2.9/crates/plinth-desktop/ui/js/live/call.js), 1 January 2027

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
