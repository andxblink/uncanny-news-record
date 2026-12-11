# RAGA avatar from one photo can be refreshed as more of a person is seen

A research method replaces guessed surfaces of a single-photo avatar, such as the back of a garment, with later images of the same person.

A full-body avatar built from a single photograph has to guess everything the photo does not show. A new research paper proposes a way to replace those guesses as real views arrive. [RAGA: Refreshable Animatable Gaussian Avatars from a Single Photo](https://arxiv.org/abs/2611.29026v1), by Sadia Mubashshira, John Quarles and Kevin Desai, was posted to arXiv on 21 November 2026.

## Guessed surfaces stay guessed

The authors describe a limit shared by single-photo avatars. Regions the photo never showed, such as the back of a garment, are hallucinated, and once the avatar is made those guesses are final. In their words in the [full paper](https://arxiv.org/html/2611.29026v1), the back of a dress or the pattern on a sleeve stays hallucinated no matter how much of the person is seen afterwards.

That distinction matters for anyone looking at an avatar. Part of what appears on screen was observed, and part was inferred from priors the model learned in training. The two can look equally solid.

## How the refresh works

RAGA creates a full-body Gaussian avatar from one image in about one second. When new images of the same person become available, for example as someone turns during a video call, each one is projected onto the same body-surface map the system used for the original photo. The observations are accumulated as running sums weighted by visibility and viewing angle, and the combined map is decoded again with the same decoder. According to the paper, this needs no retraining or gradient-based optimisation, and because only the sums are stored, earlier images can be discarded. The authors built RAGA on the existing GUAVA architecture and extended it from the upper body to the full body.

## Reported results

The authors tested on 163 clips from five datasets, three of which were never used in training. They report that RAGA created from one photo outperforms the full-body feed-forward methods LHM, LHM++ and IDOL. Refreshing from later frames added 0.49 dB of PSNR overall and 0.68 dB on views turned at least 135 degrees away from the original photo, where SSIM and LPIPS also improved. Given the same 16 images on all clips, the authors report a gain of 0.15 dB for LHM++ against 0.48 dB for RAGA.

On a laptop with an RTX 3080 GPU, the paper reports 1.08 seconds to create an avatar and 48.1 ms per frame to animate it, with body fitting, matting and pose estimation included in those times.

## Limits the authors state

The improvements concentrate on surfaces the photo missed. On views the photo already covered, the authors report that refreshing slightly worsens LPIPS. In one case they diagnosed, surfaces seen edge-on at the silhouette picked up background colour. When body and camera parameters are estimated from the images rather than supplied, quality stays well below the supplied-parameter setting, and the baselines were not evaluated under those conditions. Combining the refresh with per-subject fine-tuning lowered quality, and the gating rules of the live version are not validated. The paper says code will be released on GitHub.

The method does not remove invention from a single-photo avatar. It gives the avatar a way to swap invented detail for observed detail when more footage of the same person exists, and until then the unseen parts remain a model's guess.

## Sources

- [arXiv: RAGA: Refreshable Animatable Gaussian Avatars from a Single Photo](https://arxiv.org/abs/2611.29026v1), 21 November 2026
- [arXiv: RAGA full text (HTML)](https://arxiv.org/html/2611.29026v1), 21 November 2026

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
