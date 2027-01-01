# Mili lets two synthetic speech voices sing a duet in a browser

Mili says it gave two existing voices the ability to hold a note and sing in harmony without retraining either voice.

Mili, a program that reads text aloud, [introduced singing in web browsers with version 0.3.4](https://github.com/kevinzhow/mili-tts/releases/tag/v0.3.4) at 09:27 UTC on 1 January. Two of its speaking voices, `linxi` and `suqing`, could now sing together. Mili says it changed the software that controls the voices without retraining them.

In a [duet](https://github.com/kevinzhow/mili-tts/blob/v0.3.4/web/site/sing.js), `linxi` takes the melody and `suqing` sings the harmony. Both get the same words on the same beats. Switch to a canon and `suqing` goes first. `linxi` waits a few beats, then starts the same tune from the beginning while `suqing` carries on.

The [melody editor](https://github.com/kevinzhow/mili-tts/releases/tag/v0.3.4) lets you drag a note up or down to change its pitch, hear a piano preview and have Mili work out a harmony. A third voice, `luchuan`, remains on the [list of speaking voices](https://github.com/kevinzhow/mili-tts/releases/tag/v0.3.4). The [code for singing](https://github.com/kevinzhow/mili-tts/blob/v0.3.4/web/site/sing.js) lists only `linxi` and `suqing`.

## Which part of a word gets the extra time?

Imagine holding the word *seat* for a long note. The sound to stretch is the *ee* between the *s* and the *t*. That’s how [version 0.3.4 divides up the time](https://github.com/kevinzhow/mili-tts/blob/v0.3.4/web/wasm/src/singing.rs). It limits how long the consonants can take and gives the vowel the time left on the note. The software can also introduce a slight regular rise and fall in pitch, called vibrato, partway through the vowel.

For [rap](https://github.com/kevinzhow/mili-tts/blob/v0.3.4/web/wasm/src/singing.rs), Mili times spoken phrases to a beat. A short phrase can finish early and leave a gap. If too many syllables crowd into the available time, the program speeds them up.

In a duet, each voice also [drives its own animation](https://github.com/kevinzhow/mili-tts/releases/tag/v0.3.4) of Mili’s rice grain mascot. The [animation code](https://github.com/kevinzhow/mili-tts/blob/v0.3.4/web/site/mascot.js) uses the sound to choose among six mouth shapes, including a rounded mouth for an *oh* sound and a wider one for *ee*.

## What came before the duet

Mili published [version 0.3.3](https://github.com/kevinzhow/mili-tts/releases/tag/v0.3.3) at 06:31 UTC on 1 January. It let users supply pronunciation dictionaries for Mandarin and English. A user’s entry takes precedence over the built-in rules. In English, for example, the entry can [specify which syllable to stress](https://github.com/kevinzhow/mili-tts/blob/v0.3.3/README.md).

That release also included [instructions for training a custom voice](https://github.com/kevinzhow/mili-tts/blob/v0.3.3/README.md). Developers can use recordings to teach Mili a new voice. The program stores what it learns in a small file called a voice adapter and leaves the shared speech model alone. At 06:22 UTC, Mili [posted a copy of that model for training on Hugging Face](https://huggingface.co/kevinzhow/mili-tts/commit/c9bf052c2b6ae813397002a578d862d88e15d766). The project says the [model files it used to generate speech](https://github.com/kevinzhow/mili-tts/releases/tag/v0.3.3) were unchanged from version 0.3.1.

Mili says the three voices still read text aloud [in version 0.3.4](https://github.com/kevinzhow/mili-tts/releases/tag/v0.3.4) exactly as they did in version 0.3.3.

## What changed in version 0.3.5

At 13:46 UTC on 1 January, Mili released [version 0.3.5](https://github.com/kevinzhow/mili-tts/releases/tag/v0.3.5). Mili says the update aims to smooth out held vowels and the changes in pitch between notes. Take that long *ee* in *seat*. The [new code for held vowels](https://github.com/kevinzhow/chibi_tts_flutter/blob/d47674645dfafd134ba8099ca83a35a155a7daa0/rust/crates/tts/src/model.rs) keeps the start and end short. The longer the vowel lasts, the more time goes to the middle of the *ee*.

On a leap to a much higher note, [version 0.3.4](https://github.com/kevinzhow/mili-tts/blob/v0.3.4/web/wasm/src/singing.rs) could briefly take the pitch above its target before settling back. The [pitch controls in version 0.3.5](https://github.com/kevinzhow/mili-tts/blob/v0.3.5/web/wasm/src/singing.rs) drop that extra rise but keep the glide between notes and the vibrato.

Would a listener who knew one of those speaking voices recognise it in a duet? The release notes for [0.3.4](https://github.com/kevinzhow/mili-tts/releases/tag/v0.3.4) and [0.3.5](https://github.com/kevinzhow/mili-tts/releases/tag/v0.3.5) report no listening test that answers that question. Uncanny did not listen to the output or assess the quality of the singing.

## Sources

- [Mili: Version 0.3.4 release notes](https://github.com/kevinzhow/mili-tts/releases/tag/v0.3.4), 1 January 2027
- [Mili: Duet and canon code, sing.js](https://github.com/kevinzhow/mili-tts/blob/v0.3.4/web/site/sing.js), 1 January 2027
- [Mili: Singing and rap code, singing.rs](https://github.com/kevinzhow/mili-tts/blob/v0.3.4/web/wasm/src/singing.rs), 1 January 2027
- [Mili: Mouth animation code, mascot.js](https://github.com/kevinzhow/mili-tts/blob/v0.3.4/web/site/mascot.js), 1 January 2027
- [Mili: Version 0.3.3 release notes](https://github.com/kevinzhow/mili-tts/releases/tag/v0.3.3), 1 January 2027
- [Mili: Pronunciation and voice training guide, version 0.3.3](https://github.com/kevinzhow/mili-tts/blob/v0.3.3/README.md), 1 January 2027
- [Mili: Version 0.3.3 training files on Hugging Face](https://huggingface.co/kevinzhow/mili-tts/commit/c9bf052c2b6ae813397002a578d862d88e15d766), 1 January 2027
- [Mili: Version 0.3.5 release notes](https://github.com/kevinzhow/mili-tts/releases/tag/v0.3.5), 1 January 2027
- [Chibi TTS: Held vowels in the code used by Mili 0.3.5](https://github.com/kevinzhow/chibi_tts_flutter/blob/d47674645dfafd134ba8099ca83a35a155a7daa0/rust/crates/tts/src/model.rs), 1 January 2027
- [Mili: Pitch and vibrato code, version 0.3.5](https://github.com/kevinzhow/mili-tts/blob/v0.3.5/web/wasm/src/singing.rs), 1 January 2027

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
