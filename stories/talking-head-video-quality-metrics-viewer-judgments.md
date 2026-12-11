# Viewers judged talking-head videos. Common lip-sync scores often disagreed

In a lab study, 15 viewers compared AI talking-head videos for image quality, lip sync and head motion. Several widely used scores matched them poorly.

Researchers who build talking-head generators usually grade them with automated scores. A controlled experiment posted on arXiv on 11 March 2024 asked whether those scores agree with people. Often they did not. [Weixia Zhang and colleagues](https://arxiv.org/abs/2403.06421) found that two standard image measures and two of three SyncNet-based lip-sync measures scored below 0.5 on the paper's agreement scale, which runs from 0 to 1.

## Three separate judgments

The team generated videos with four methods: Wav2Lip, MakeItTalk, AD-NeRF and DFA-NeRF. Each method animated the same real speakers from the same audio, at 256 by 256 pixels and 25 frames per second. Fifteen participants then compared pairs of videos in a lab, on a 24-inch monitor under standard office lighting, according to the [paper](https://arxiv.org/pdf/2403.06421).

For each pair they chose the better video on one criterion at a time: visual quality, lip-audio synchronisation or how natural the head movement looked. The study collected 2,700 judgments in total. Asking separately matters because each method failed in its own way. Wav2Lip, trained with a lip-sync discriminator, did well on synchronisation but less well on the rest of the face. The two NeRF methods produced more natural head movement, while AD-NeRF showed visible gaps between head and torso. Participants agreed with each other less on lip sync than on the other two criteria.

## Which scores agreed with people

The authors rated each automated measure with a two-alternative forced choice (2AFC) score. For each pair, a measure earns the share of viewers who chose the video it picked: a pick backed by 80% of votes earns 0.8, the opposite pick 0.2. Only pairs where at least 75% of votes went one way were used.

For visual quality, PSNR and SSIM, the de facto standard measures in the field, scored between 0.38 and 0.44, depending on how frames were combined. They compare each generated frame with the original and penalise frames that look fine but are slightly out of alignment. Newer image and video quality models did better. The best result, 0.78, came from a model called UNIQUE when the worst frames were given most weight, which suggests that short bursts of artefacts dominate how a whole video is judged.

For lip sync, the widely used SyncNet measures LSE-D and LSE-C scored 0.28 and 0.23, and LSE-O 0.58. A landmark distance around the mouth reached 0.76 but needs the original video for comparison. Without one, a method called SparseSync reached 0.68. For head movement, a video-similarity measure called ViSiL scored 0.85, against 0.64 for a landmark distance on the face contour.

## Limits

Fifteen viewers and four generation methods published between 2020 and 2022 make this a small study. The videos were low resolution and the paper reports preferences between pairs, not ratings of realism or comfort. It was first posted as a preprint and later appeared in the [proceedings](https://doi.org/10.1109/ICIP51287.2024.10647543) of the 2024 IEEE International Conference on Image Processing (ICIP), held in Abu Dhabi from 27 to 30 October 2024.

A separate [preprint](https://arxiv.org/abs/2411.09066v3) on photorealistic avatars by Ross Cutler and colleagues, first posted on 13 November 2024, reached a related conclusion by another route. The version cited here, v3, is dated 5 April 2025. Crowdsourced raters scored avatars on ten qualities, including realism, trust and creepiness. The authors compared eight avatar models over 31 clips, with PSNR, SSIM, LPIPS, FID and FVD computed on the head and torso. They report weak correlations between those measures and the qualities rated on the avatar alone. Emotion accuracy, rated against the original video, correlated moderately with PSNR, SSIM and LPIPS. Computed on the face only, FID correlated moderately to well across all dimensions.

Both studies point the same way. A system that tops an automated chart has not necessarily produced a face that looks right to the people watching it.

## Sources

- [arXiv: Zhang et al., A Comparative Study of Perceptual Quality Metrics for Audio-driven Talking Head Videos](https://arxiv.org/abs/2403.06421), 11 March 2024
- [arXiv: Zhang et al., full text (PDF)](https://arxiv.org/pdf/2403.06421), 11 March 2024
- [IEEE: Zhang et al., ICIP 2024 proceedings, pages 1218 to 1224](https://doi.org/10.1109/ICIP51287.2024.10647543), October 2024
- [arXiv: Cutler et al., A multidimensional measurement of photorealistic avatar quality of experience, v3](https://arxiv.org/abs/2411.09066v3), first posted 13 November 2024, v3 dated 5 April 2025

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
