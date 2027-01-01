# Alibaba’s Qwen-Audio-4-TTS can pair one cloned voice with another’s rhythm

Alibaba Cloud says its new speech model can read text in the voice of one speaker while following the rhythm and intonation of a second.

Alibaba Cloud says its new text-to-speech model can draw on two cloned voices to read a single line. In the [company’s example](https://help.aliyun.com/zh/model-studio/voice-cloning-user-guide), one voice supplies the distinctive sound of the speaker. The other supplies the way the speaker delivers the words.

Alibaba Cloud [released Qwen-Audio-4-TTS on 30 December 2026](https://help.aliyun.com/zh/model-studio/newly-released-models). It lists audiobooks, podcasts and dubbing for film and television among the uses for the model.

Imagine an audiobook narrator reading the line “You came back.” In one reading the voice rises at the end, as if the narrator can hardly believe it. In another, the last word falls away. In [Alibaba’s model](https://help.aliyun.com/zh/model-studio/qwen-audio-tts-client-events), that rise or fall could come from a different reader than the one whose voice you recognise.

## What each voice contributes

Alibaba’s [technical reference](https://help.aliyun.com/zh/model-studio/qwen-audio-tts-client-events) calls the distinctive sound of the first voice its timbre. The second clone supplies the speaking style, including the rhythm and the rise and fall of the pitch. That pattern is called prosody.

Alibaba [already offered voice cloning in Qwen-Audio-3.1-TTS-Plus](https://help.aliyun.com/zh/model-studio/newly-released-models), along with controls for emotion, speed and volume. The company [lists the option to combine two clones specifically for version 4](https://help.aliyun.com/zh/model-studio/qwen-audio-tts-client-events). Both must be [clones made for this model](https://help.aliyun.com/zh/model-studio/voice-cloning-user-guide). A voice from the company’s [built-in selection](https://help.aliyun.com/zh/model-studio/qwen-audio-tts-client-events) cannot fill either part.

Would a listener recognise either reader? The [developer documentation](https://help.aliyun.com/zh/model-studio/qwen-audio-tts-client-events) describes two priorities. The default favours smooth, natural speech. A second mode for clones aims to keep the delivery close to the recording. The example gives no listening test results for the combined voice.

## Permission and labels

Alibaba Cloud [lists voice cloning for this model](https://help.aliyun.com/zh/model-studio/voice-cloning-user-guide) in its Beijing and Singapore service regions. It says custom voices stay available for long-term use by default. Customers can [delete a voice they no longer need](https://help.aliyun.com/zh/model-studio/voice-cloning-user-guide).

Under the [Chinese terms for Alibaba Cloud’s Model Studio](https://terms.alicdn.com/legal-agreement/terms/common_platform_service/20230728213935489/20230728213935489.html), users must own the material they submit or have permission from the rights holders to process it. The [cloning guide](https://help.aliyun.com/zh/model-studio/voice-cloning-user-guide) does not say how the service checks whether both speakers agreed to a combined reading.

According to the [developer reference](https://help.aliyun.com/zh/model-studio/qwen-audio-tts-client-events), the service can embed a hidden tag in WAV, MP3 and Opus files to identify the audio as AI-generated. That tag is off by default.

[Clause 4.3.1(3) of the service terms](https://terms.alicdn.com/legal-agreement/terms/common_platform_service/20230728213935489/20230728213935489.html) sets out a separate duty for users. When they publish or share “information that is not real” (our translation of 非真实信息) created with the service, they must label it prominently as required by law.

## Sources

- [Alibaba Cloud: Model releases and updates (in Chinese)](https://help.aliyun.com/zh/model-studio/newly-released-models), 30 December 2026 entries
- [Alibaba Cloud: Voice cloning (in Chinese)](https://help.aliyun.com/zh/model-studio/voice-cloning-user-guide), read 30 December 2026
- [Alibaba Cloud: Qwen-Audio-TTS client events (in Chinese)](https://help.aliyun.com/zh/model-studio/qwen-audio-tts-client-events), read 30 December 2026
- [Alibaba Cloud: Model Studio service agreement (in Chinese)](https://terms.alicdn.com/legal-agreement/terms/common_platform_service/20230728213935489/20230728213935489.html), effective 2 September 2026

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
