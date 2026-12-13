# NeurIPS paper InstantHand builds an animatable 3D hand avatar from one image in seconds

UNIST researchers report a model that turns one hand photo into a posable 3D hand in about 3.3 seconds, with no fitting to each person.

Researchers at UNIST, a university in South Korea, report a model that turns one photo of a hand into a 3D hand avatar: a digital copy of that hand that can be bent into new poses and seen from new angles. It makes that copy in a single pass in about 3.3 seconds, without first fitting the model to each person. The fitted methods it was compared with took about 23 to 93 minutes. The paper, [InstantHand: Feed-Forward 3D Gaussian Splatting for Animatable Hand Avatar Reconstruction from a Single Image](https://arxiv.org/abs/2611.08330v1), is by Chanho Kim, Muhammad Salman Ali, Kyeonghwan Gwak, Muhammad Shaheryar, Incheol Park, Jeongwan On and Seungryul Baek. It was accepted at NeurIPS 2026, a major machine learning conference. The conference's [poster page](https://neurips.cc/virtual/2026/poster/150475) gives a publication date of 25 September 2026 and lists a poster session on 8 December 2026. The authors submitted it to arXiv, an open archive for research papers, on 5 November 2026.

## Why hands are hard

Hands are thin, bend at many joints and often hide parts of themselves, so one photo leaves much of the hand unseen. According to the [paper](https://arxiv.org/pdf/2611.08330v1), most existing hand avatar methods need several cameras or a video, plus slow fitting for each individual. The authors name two typical faults in fast methods that work from one image: fingers that come out too thick, and skin colours that drift toward a learned average instead of keeping the person's own skin tone and texture.

InstantHand builds the hand from many small, soft 3D points, a technique called Gaussian splatting, attached to MANO, a standard digital hand model that can be posed. One training rule, which the authors call Soft Alpha Band, focuses on the hand's outline to keep fingers slim. Another step copies colours from the photo wherever the hand was actually visible, and fills hidden areas with what the model learned from training data.

## What the paper reports

The authors report that the model's main step takes 2.84 seconds on one NVIDIA A100, a data-centre graphics processor. Finding the hand's outline, pose and camera angle in a raw photo adds about 0.46 seconds, giving about 3.30 seconds from photo to avatar. That cost is paid once per hand. The finished avatar then draws about 161 new frames per second at 256 by 256 pixels. The paper says it does not claim real-time creation of the avatar.

Image quality was scored with PSNR, a common measure of how closely a rendered picture matches the real one, in decibels (dB), where higher is better. On the InterHand2.6M dataset, InstantHand scored 26.21 dB, against 26.11 dB for the best method that was fitted to each person. On a second dataset, HanCo, which was not used in training, it stayed within 0.14 dB of the best fitted methods. Those methods needed 1,380 to 5,579 seconds per avatar, which the authors describe as an "over 400×" lower cost of making an avatar.

The authors list limits. Hidden surfaces are guessed, not observed, and a visible seam can appear where copied and guessed colours meet. Shading in the original photo is carried into every new pose. Wrinkles and shadows that would form when fingers bend strongly are not created, and the avatar ends at the wrist.

## Why it matters

The authors describe hands as the main tool for fine interaction in virtual reality, telepresence (being present at a distance through screens or headsets) and gaming. A fast route from one photo to a posable copy of a person's own hand would let avatars show that person's hands instead of a generic pair.

The paper's ethics section says skin texture, vein-like patterns and nail features "may be identifying", and that rebuilt avatars could be misused to pose as someone else or to make deceptive fake media. It recommends asking for informed consent and protecting hand avatars as "biometric-adjacent data", meaning data close to the body traits used to identify people.

## Sources

- [arXiv: InstantHand: Feed-Forward 3D Gaussian Splatting for Animatable Hand Avatar Reconstruction from a Single Image](https://arxiv.org/abs/2611.08330v1), 5 November 2026
- [Kim et al.: InstantHand (PDF)](https://arxiv.org/pdf/2611.08330v1), 5 November 2026
- [NeurIPS 2026: InstantHand poster](https://neurips.cc/virtual/2026/poster/150475), 25 September 2026

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
