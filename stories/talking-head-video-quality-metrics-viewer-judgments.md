# Viewers judged talking-head videos. Common lip-sync scores often disagreed

In a lab study, 15 viewers compared AI talking-head videos for image quality, lip sync and head motion. Several widely used scores matched them poorly.

Researchers who build talking-head generators usually grade them with automated scores. A controlled experiment posted on arXiv on 11 March 2024 asked whether those scores agree with people. Often they did not. [Weixia Zhang and colleagues](https://arxiv.org/abs/2403.06421) found that two standard image measures and two of three SyncNet-based lip-sync measures agreed with viewers' preferences less than half the time.

## Three separate judgments

The team generated videos with four methods: Wav2Lip, MakeItTalk, AD-NeRF and DFA-NeRF. Each method animated the same real speakers from the same audio, at 256 by 256 pixels and 25 frames per second. Fifteen participants then compared pairs of videos in a lab, on a 24-inch monitor under standard office lighting, according to the [paper](https://arxiv.org/pdf/2403.06421).

For each pair they chose the better video on one criterion at a time: visual quality, lip-audio synchronisation or how natural the head movement looked. The study collected 2,700 judgments in total. Asking separately matters because each method failed in its own way. Wav2Lip, trained with a lip-sync discriminator, did well on synchronisation but less well on the rest of the face. The two NeRF methods produced more natural head movement, while AD-NeRF showed visible gaps between head and torso. Participants agreed with each other less on lip sync than on the other two criteria.

## Which scores agreed with people

The authors scored each automated measure by how often it picked the video people preferred, using only pairs where at least 75% of votes went one way.

For visual quality, PSNR and SSIM, the de facto standard measures in the field, scored between 0.38 and 0.44, depending on how frames were combined. They compare each generated frame with the original and penalise frames that look fine but are slightly out of alignment. Newer image and video quality models did better. The best result, 0.78, came from a model called UNIQUE when the worst frames were given most weight, which suggests that short bursts of artefacts dominate how a whole video is judged.

For lip sync, the widely used SyncNet measures LSE-D and LSE-C scored 0.28 and 0.23, and LSE-O 0.58. A landmark distance around the mouth reached 0.76 but needs the original video for comparison. Without one, a method called SparseSync reached 0.68. For head movement, a video-similarity measure called ViSiL scored 0.85, against 0.64 for a landmark distance on the face contour.

## Limits

Fifteen viewers and four generation methods published between 2020 and 2022 make this a small study. The videos were low resolution and the paper reports preferences between pairs, not ratings of realism or comfort. It is a preprint.

A separate [2024 preprint](https://arxiv.org/abs/2411.09066v3) on photorealistic avatars reached a related conclusion by another route. It asked crowd raters about ten qualities, including realism, trust and creepiness, and reports that nine of them correlate only weakly with PSNR, SSIM, LPIPS, FID and FVD.

Both studies point the same way. A system that tops an automated chart has not necessarily produced a face that looks right to the people watching it.

## Sources

- [arXiv: Zhang et al., A Comparative Study of Perceptual Quality Metrics for Audio-driven Talking Head Videos](https://arxiv.org/abs/2403.06421), 11 March 2024
- [arXiv: Zhang et al., full text (PDF)](https://arxiv.org/pdf/2403.06421), 11 March 2024
- [arXiv: A multidimensional measurement of photorealistic avatar quality of experience](https://arxiv.org/abs/2411.09066v3), 2024

*This post was written with AI. Every claim was checked against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
