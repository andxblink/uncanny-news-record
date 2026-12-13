# NeurIPS paper InstantHand builds an animatable 3D hand avatar from one image in seconds

UNIST researchers report a feed-forward model that turns one hand photo into a posable 3D avatar in about 3.3 seconds, without per-person fitting.

Researchers at UNIST in South Korea report a model that turns a single image of a hand into an animatable 3D avatar that can be shown in new poses and from new angles, without fitting the model to each person. The paper, [InstantHand: Feed-Forward 3D Gaussian Splatting for Animatable Hand Avatar Reconstruction from a Single Image](https://arxiv.org/abs/2611.08330v1), is by Chanho Kim, Muhammad Salman Ali, Kyeonghwan Gwak, Muhammad Shaheryar, Incheol Park, Jeongwan On and Seungryul Baek. It is a NeurIPS 2026 paper: the conference's [poster page](https://neurips.cc/virtual/2026/poster/150475) gives a publication date of 25 September 2026 and schedules the poster session for 8 December 2026. The authors submitted it to arXiv on 5 November 2026.

## Why hands are hard

Hands are thin, highly articulated and often hide parts of themselves, which makes a single photo an incomplete record. According to the [paper](https://arxiv.org/pdf/2611.08330v1), most existing hand avatar methods rely on multi-view capture or video and on optimisation for each individual. The authors also identify two typical faults in fast single-image methods: fingers that come out too thick, and colours that drift toward a learned average instead of keeping the person's own skin tone and texture.

InstantHand builds the avatar from small 3D Gaussian points anchored to MANO, a standard parametric hand model. A regulariser called Soft Alpha Band concentrates training on the hand's outline to keep fingers slim. A second component carries colours over from the source photo where the hand was actually visible, and fills hidden areas from the learned prior.

## What the paper reports

The authors report that the avatar network takes 2.84 seconds on one NVIDIA A100 GPU, and that the finished avatar renders at 161 frames per second at 256 by 256 pixels. Estimating the hand mask, pose and camera from a raw image adds about 0.46 seconds, giving about 3.30 seconds end to end. The paper states that it does not claim real-time acquisition.

On the InterHand2.6M dataset, it reports matching the strongest baseline that was optimised per person, with 26.21 versus 26.11 dB PSNR. On a second dataset, HanCo, which was not used in training, InstantHand stayed within 0.14 dB PSNR of the best fitted baselines. Those baselines needed 1,380 to 5,579 seconds per avatar, which the authors express as "over 400×" faster.

The authors list limits. Hidden surfaces are guessed, not observed, and can show visible seams where observed and guessed colours meet. Shading in the source photo is carried into every new pose. Wrinkles and shadows that would form under strong bending are not generated, and the avatar ends at the wrist.

## Why it matters

The authors frame hands as the main interface for fine interaction in virtual reality, telepresence and gaming. A fast route from one photo to a posable, personalised hand would let such avatars carry their owner's own hands instead of a generic pair.

The paper's ethics section notes that skin texture, vein-like patterns and nail features "may be identifying" and that reconstructed avatars could be misused for impersonation or deceptive synthetic media. It recommends informed consent and treating hand avatars as "biometric-adjacent data".

## Sources

- [arXiv: InstantHand: Feed-Forward 3D Gaussian Splatting for Animatable Hand Avatar Reconstruction from a Single Image](https://arxiv.org/abs/2611.08330v1), 5 November 2026
- [Kim et al.: InstantHand (PDF)](https://arxiv.org/pdf/2611.08330v1), 5 November 2026
- [NeurIPS 2026: InstantHand poster](https://neurips.cc/virtual/2026/poster/150475), 25 September 2026

*This post was written with AI. Every claim was checked against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
