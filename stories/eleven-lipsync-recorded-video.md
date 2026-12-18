# ElevenLabs launches a model that changes a filmed speaker's mouth to match new audio

Eleven Lipsync re-times the mouths of people in finished video to a new audio track. Its policy bans copying a living person's likeness without consent.

The voice AI company ElevenLabs has released Eleven Lipsync, a model that takes an existing video and a new audio track and changes the mouths of the people on screen so they appear to say the new words. [ElevenLabs announced it on 17 December 2026](https://elevenlabs.io/blog/eleven-lipsync) as its first lip sync model. It is available in the company's ElevenAPI developer platform, its ElevenCreative app and its hosted MCP server, a standard way for AI assistants to use outside tools.

## What it changes

According to [the product documentation](https://elevenlabs.io/docs/overview/capabilities/lipsync), only the mouth and lower face change. Each person's identity and expression, and the rest of the frame, "stay as filmed". The model moves only the people who are speaking on screen, so listeners and people in reaction shots keep their original faces even when the audio contains speech.

ElevenLabs presents the model first as a step after dubbing: a translated voice track is laid over a video, and the speaker's lips are then matched to the new language. The company lists brands delivering "one spot to every market, with the spokesperson speaking each language on camera", and teams localizing training, webinars and executive messages. It also says the model works beyond translation: it can "re-voice an ad hook or replace a line in finished footage, without needing to reshoot", as long as each speaker's new lines keep the length of the original ones. The documentation adds a new vocal on a performance video as a further use.

## Limits the company states

The documentation says the model works only on pre-recorded video. It does not work in real time, does not make video from a still image and does not animate avatars. Users cannot choose which person in a group scene is synced. Quality drops, it says, with faces in profile, hands or microphones in front of the mouth, fast motion and quick cuts, and scenes where it is unclear who is speaking. "A perfect result can't be guaranteed on every shot", the page says, and it tells users to review the video before they publish it.

A video can run up to 60 minutes at 1080p or below, or 15 minutes up to 4K. [The developer guide](https://elevenlabs.io/docs/eleven-api/guides/cookbooks/lipsync) says jobs are billed by the length of the source video, with 4K at 1.5 times the standard rate. The pages cite no independent test of the results, so what the model does is reported here as the company describes it.

## Consent and disclosure

The Lipsync announcement and the two documentation pages do not describe any check that the people on screen agreed to have their mouths changed. The rules sit in the company's general policies. [The Prohibited Use Policy](https://elevenlabs.io/use-policy), last updated 9 October 2026, forbids "cloning, synthesizing, or impersonating the voice, identity, or likeness of any living individual without their explicit and informed consent or other valid authorization". It also bans deceptive advertisements and requires users to "clearly disclose when people are interacting with AI where required by law or where failing to do so would materially mislead them".

[The Terms of Service](https://elevenlabs.io/terms-of-use) say users may not provide input or create output for which they do not have all the necessary rights. Under the policy, responsibility for following the law remains with the user. The policy names two ways to report misuse. Anyone who believes content or activity on the company's services violates the policy, which covers using a person's likeness without consent, can report it through a general form. A separate "Unauthorized Use of Voice report" is for people who believe their own voice was used without their consent.

## Sources

- [ElevenLabs: Introducing Eleven Lipsync, Our First Lip Sync Model](https://elevenlabs.io/blog/eleven-lipsync), 17 December 2026
- [ElevenLabs Docs: Eleven Lipsync](https://elevenlabs.io/docs/overview/capabilities/lipsync), read 17 December 2026
- [ElevenLabs Docs: Lipsync developer guide](https://elevenlabs.io/docs/eleven-api/guides/cookbooks/lipsync), read 17 December 2026
- [ElevenLabs: Prohibited Use Policy](https://elevenlabs.io/use-policy), 9 October 2026
- [ElevenLabs: Terms of Service (Non-EEA)](https://elevenlabs.io/terms-of-use), 9 October 2026

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
