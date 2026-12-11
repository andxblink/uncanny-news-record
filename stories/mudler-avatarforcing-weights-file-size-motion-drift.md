# Repackaged Avatar Forcing weights: the smallest file drifted, says uploader

A developer posted three GGUF precision variants of the Avatar Forcing talking-head model and recommends the middle one after the smallest showed motion drift.

A developer publishing as mudler has posted three converted versions of the Avatar Forcing talking-head model on Hugging Face, and recommends the middle-sized one. According to the [model card](https://huggingface.co/mudler/avatarforcing-cpp-gguf), the smallest version still produced sharp frames with matching lip movement, but its motion drifted away from the full-precision version over time and fell short of the uploader's quality bar.

## What was released

The [upload history](https://huggingface.co/mudler/avatarforcing-cpp-gguf/commits/main) shows three GGUF variants added on 26 November 2026, in this order: F32, F16 and Q8_0. These are not a new model. They repackage the weights of Avatar Forcing, a model by Ki et al. presented at CVPR, whose [original code is on GitHub](https://github.com/TaekyungKi/AvatarForcing). The uploader describes the files as a format conversion for noncommercial use.

The [model card](https://huggingface.co/mudler/avatarforcing-cpp-gguf) says the model turns a single portrait and a speech recording into an animated talking head. The resulting video plays at 25 frames per second. That figure is the playback frame rate, not the generation speed. The card reports generation speed separately: with the F32 file on an NVIDIA Thor, the uploader measured steady-state blocks generating faster than real time, while generation on a CPU was slower.

## The size trade-off

The three files measure 1,181,132,992, 703,769,248 and 490,572,448 bytes. By our calculation from those sizes, the F16 file is 40.42% smaller than F32, and the Q8_0 file is 30.29% smaller than F16. The model card's rounded figures of 40% and 30% agree.

The uploader's own comparison favours F16. In their tests, Q8_0 kept the lips in sync and the image sharp, but movement accumulated drift relative to the F32 reference.

## What this does and does not show

These are one developer's checks against their own threshold. No independent viewer test is reported. The faster-than-real-time result applies only to the F32 file on that NVIDIA hardware. The comparisons use reference frames from two speech clips, so they do not establish how faithfully a face is preserved in general or how the files behave on other recordings.

The point for anyone judging synthetic faces is narrow but practical: a clip can look clean frame by frame and still go wrong in how it moves across seconds.

## Sources

- [mudler on Hugging Face: converted Avatar Forcing weights, model card](https://huggingface.co/mudler/avatarforcing-cpp-gguf), 26 November 2026
- [mudler on Hugging Face: upload history of the converted weights](https://huggingface.co/mudler/avatarforcing-cpp-gguf/commits/main), 26 November 2026
- [Ki et al. on GitHub: original Avatar Forcing code](https://github.com/TaekyungKi/AvatarForcing)

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
