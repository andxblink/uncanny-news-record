# WondTech releases eight voices for reading Sudanese Arabic aloud

Sudan TTS V1 comes with eight voice recordings, but WondTech gives listeners just two examples of the software reading the same line.

WondTech [released Sudan TTS V1 on 1 January](https://huggingface.co/wondtech/Sudan-TTS-V1/commit/710627895974e82b2cf8de45a7830e401f23e5b6). The software offers [eight voices](https://huggingface.co/wondtech/Sudan-TTS-V1) to read text aloud in Sudanese Arabic. WondTech gives two of those voices the same line. The speaker introduces itself as a Sudanese AI.

The [two demonstrations](https://huggingface.co/wondtech/Sudan-TTS-V1/tree/710627895974e82b2cf8de45a7830e401f23e5b6/samples) invite a direct comparison. Play the first recording, then the second. Where does each voice pause? What happens to its pitch as it asks the closing question? The [text above the players](https://huggingface.co/wondtech/Sudan-TTS-V1) stays the same, down to the little marks above and below the Arabic letters that guide pronunciation.

WondTech says it adapted [Chatterbox Multilingual](https://huggingface.co/wondtech/Sudan-TTS-V1), an existing speech generator, for Sudanese Arabic. It lists four voices as male and four as female. The first entry in each group gets a turn in the demonstration.

## What changes when you pick a voice

Suppose a producer wants to hear a line of dialogue in several voices before choosing one for a video. In [WondTech’s program](https://huggingface.co/wondtech/Sudan-TTS-V1/blob/710627895974e82b2cf8de45a7830e401f23e5b6/speak_sudan.py), the producer can keep the line and change just the name of the voice. That choice tells the program which recording to give the speech model as an example of how to sound.

Each choice has a pair of files in the [voices folder](https://huggingface.co/wondtech/Sudan-TTS-V1/tree/710627895974e82b2cf8de45a7830e401f23e5b6/voices). One contains audio and the other contains text. The [program](https://huggingface.co/wondtech/Sudan-TTS-V1/blob/710627895974e82b2cf8de45a7830e401f23e5b6/speak_sudan.py) builds its list of choices from the names of the audio files. If the producer skips the voice setting, the program uses the first male voice by default.

Take the second male voice. WondTech’s [index of recordings](https://huggingface.co/wondtech/Sudan-TTS-V1/blob/710627895974e82b2cf8de45a7830e401f23e5b6/voices/voices_index.json) lists a 6.63-second clip for that voice. The accompanying Arabic text mentions Port Sudan, El Obeid and El Fasher. A producer could pick that recording to voice a character asking a friend over for dinner. The [program](https://huggingface.co/wondtech/Sudan-TTS-V1/blob/710627895974e82b2cf8de45a7830e401f23e5b6/speak_sudan.py) takes the words to say from the producer and passes the recording along separately. It does not read the accompanying text file.

Neither the [voice index](https://huggingface.co/wondtech/Sudan-TTS-V1/blob/710627895974e82b2cf8de45a7830e401f23e5b6/voices/voices_index.json) nor the [model card](https://huggingface.co/wondtech/Sudan-TTS-V1) says how WondTech obtained the eight recordings or whether the speakers agreed to this use.

## What a listener can compare

The [eight clips](https://huggingface.co/wondtech/Sudan-TTS-V1/tree/710627895974e82b2cf8de45a7830e401f23e5b6/voices) let a listener hear the examples that guide the software. Each comes with a [different passage](https://huggingface.co/wondtech/Sudan-TTS-V1/blob/710627895974e82b2cf8de45a7830e401f23e5b6/voices/voices_index.json). A pause in one clip might owe as much to the words in that passage as to the way the speaker talks.

WondTech’s [two demonstrations](https://huggingface.co/wondtech/Sudan-TTS-V1) hold the words constant. They leave open how the other six voices would deliver the question and how easily listeners could tell the voices apart in a longer conversation.

## Sources

- [WondTech: Sudan TTS V1 release on Hugging Face](https://huggingface.co/wondtech/Sudan-TTS-V1/commit/710627895974e82b2cf8de45a7830e401f23e5b6), 1 January 2027
- [WondTech: Sudan TTS V1 model card and audio demonstrations](https://huggingface.co/wondtech/Sudan-TTS-V1), 1 January 2027
- [WondTech: Sudan TTS V1 sample recordings](https://huggingface.co/wondtech/Sudan-TTS-V1/tree/710627895974e82b2cf8de45a7830e401f23e5b6/samples), 1 January 2027
- [WondTech: speak_sudan.py](https://huggingface.co/wondtech/Sudan-TTS-V1/blob/710627895974e82b2cf8de45a7830e401f23e5b6/speak_sudan.py), 1 January 2027
- [WondTech: Sudan TTS V1 voice files](https://huggingface.co/wondtech/Sudan-TTS-V1/tree/710627895974e82b2cf8de45a7830e401f23e5b6/voices), 1 January 2027
- [WondTech: voices_index.json](https://huggingface.co/wondtech/Sudan-TTS-V1/blob/710627895974e82b2cf8de45a7830e401f23e5b6/voices/voices_index.json), 1 January 2027

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
