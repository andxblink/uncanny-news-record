# Mili adds browser duets for two synthetic speech voices

Mili says it now starts with the timing of ordinary speech, then stretches the vowels to fit the tune.

Mili, a program that reads text aloud, [introduced singing in web browsers with version 0.3.4](https://github.com/kevinzhow/mili-tts/releases/tag/v0.3.4) on 1 January. The project says it gave two of its speaking voices, `linxi` and `suqing`, solo and duet parts without retraining either voice.

In the [code for a duet](https://github.com/kevinzhow/mili-tts/blob/v0.3.4/web/site/sing.js), `linxi` takes the melody and `suqing` takes the harmony. Both get the same words on the same beats. In a canon, the voices take turns starting the same tune. Here `suqing` goes first. A few beats later, `linxi` starts at the beginning while `suqing` carries on.

The [launch notes](https://github.com/kevinzhow/mili-tts/releases/tag/v0.3.4) also describe a melody editor with a piano preview, notes you can drag up or down and an option to generate a harmony part. In a duet, each voice has its own animated rice grain mascot to mouth the words.

## Which part of a word gets the beat?

Imagine singing the word *seat* in the middle of a line. Where does the beat fall, on the *s* or on the *ee*?

Mili [revised how it handles long vowels in version 0.3.5](https://github.com/kevinzhow/mili-tts/releases/tag/v0.3.5) later that day. In [that version’s timing code](https://github.com/kevinzhow/mili-tts/blob/v0.3.5/web/wasm/src/singing.rs), the whole syllable fits inside the note. The *s* starts on the beat. The program sets aside a little time for the *s* and the *t* and gives the rest to the *ee*.

In [version 0.3.6](https://github.com/kevinzhow/mili-tts/releases/tag/v0.3.6), Mili changed the order of the work. The model first shapes the sounds of a line at speaking pace. The software then stretches them to fit the music. For a long *ee*, it [picks a strong point near the middle of the vowel](https://github.com/kevinzhow/mili-tts/blob/v0.3.6/web/wasm/src/singing.rs) and varies that choice slightly as it holds the note.

That version also moves the *s* into the [last part of the preceding note or rest](https://github.com/kevinzhow/mili-tts/blob/v0.3.6/web/wasm/src/singing.rs). Now the *ee* starts on the beat. The first note of a line is an exception because there’s no earlier note to borrow time from.

## How high to sing

With [version 0.3.7](https://github.com/kevinzhow/mili-tts/releases/tag/v0.3.7), the model gets a cue about how high or low to sing while it’s still shaping the sounds at speaking pace. The [code limits the range of that early cue](https://github.com/kevinzhow/mili-tts/blob/v0.3.7/web/wasm/src/singing.rs). It still uses the pitch written in the score to set the target for the sung note.

Mili says [the same update](https://github.com/kevinzhow/mili-tts/releases/tag/v0.3.7) makes the breath noise in the synthetic voice rise and fall in time with each simulated pulse of the vocal folds.

Would someone who knows one of the speaking voices recognise it in a duet? The release notes for [0.3.4](https://github.com/kevinzhow/mili-tts/releases/tag/v0.3.4), [0.3.5](https://github.com/kevinzhow/mili-tts/releases/tag/v0.3.5), [0.3.6](https://github.com/kevinzhow/mili-tts/releases/tag/v0.3.6) and [0.3.7](https://github.com/kevinzhow/mili-tts/releases/tag/v0.3.7) report no listening test that answers that question.

## Sources

- [Mili: Version 0.3.4 release notes](https://github.com/kevinzhow/mili-tts/releases/tag/v0.3.4), 1 January 2027
- [Mili: Duet and canon code, sing.js](https://github.com/kevinzhow/mili-tts/blob/v0.3.4/web/site/sing.js), 1 January 2027
- [Mili: Version 0.3.5 release notes](https://github.com/kevinzhow/mili-tts/releases/tag/v0.3.5), 1 January 2027
- [Mili: Syllable timing in version 0.3.5](https://github.com/kevinzhow/mili-tts/blob/v0.3.5/web/wasm/src/singing.rs), 1 January 2027
- [Mili: Version 0.3.6 release notes](https://github.com/kevinzhow/mili-tts/releases/tag/v0.3.6), 1 January 2027
- [Mili: Vowel timing in version 0.3.6](https://github.com/kevinzhow/mili-tts/blob/v0.3.6/web/wasm/src/singing.rs), 1 January 2027
- [Mili: Version 0.3.7 release notes](https://github.com/kevinzhow/mili-tts/releases/tag/v0.3.7), 1 January 2027
- [Mili: Pitch controls in version 0.3.7](https://github.com/kevinzhow/mili-tts/blob/v0.3.7/web/wasm/src/singing.rs), 1 January 2027

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
