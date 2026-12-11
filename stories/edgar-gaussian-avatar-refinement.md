# EDGAR trains a repair model for 3D head avatars on deliberately broken renderings

KAIST researchers report a diffusion model that learns from simulated avatar failures to remove blur and stretching from 3D head avatars.

Researchers at KAIST's Visual Media Lab report a method that cleans up the visual faults of 3D head avatars built from a single video or a few images, by training a repair model on avatar failures they produced on purpose. The paper, [EDGAR: Efficient Diffusion-Driven Gaussian Avatar Refinement via Synthetic Failure](https://arxiv.org/abs/2611.07909v1), is by Kwan Yun, Minhyeok Bang, Colette Suhjung Koo and Junyong Noh. It was submitted to arXiv on 5 November 2026 and appeared among new submissions in arXiv's [Graphics listing](https://arxiv.org/catchup/cs.GR/2026-11-06) on 6 November. ACM Transactions on Graphics published it online on 25 November 2026, according to its [Crossref record](https://api.crossref.org/works/10.1145/3864021).

## The problem

Head avatars made with Gaussian splatting, which builds a face from many small 3D blobs, can look photorealistic. According to the [paper](https://arxiv.org/pdf/2611.07909v1), avatars reconstructed from a single video or image still suffer from "blurring, stretching, and temporal instability", because the input does not pin down the full shape and texture of the head.

EDGAR treats those faults as something a model can learn to fix. The team built a training set, EDGAR-SET, that pairs degraded avatar renderings with the correct image and a reference image of the same person. It combines a real-capture part with 99 identities, built from the NeRSemble dataset, and a synthetic part with 1,500 identities. The paper describes the whole set as 400,000 high-resolution images. A one-step diffusion model, guided by identity features from the self-supervised Sapiens model, learns to turn the broken frames back into clean ones.

The repaired views are then used to retrain one avatar, so the diffusion model is not needed when the finished avatar is rendered. The paper says the refined avatar keeps approximately the original rendering rate. On one NVIDIA RTX 3090 it measured 49.4 frames per second against 50.3 before refinement for CAP4D, 826.3 against 813.8 for RGBAvatar and 156.1 against 153.4 for GaussianAvatars.

## What the paper reports

The authors tested EDGAR on avatars from three reconstruction methods, CAP4D, RGBAvatar and GaussianAvatars. They report gains in perceptual and reconstruction measures over the raw avatars and over an SDEdit-style refinement baseline, with gains that depend on the starting avatar and the metric. On one NVIDIA RTX 3090, refinement took 5.04, 7.96 and 16.60 minutes on average for the three methods, a one-time cost per avatar.

In a web-based user study, 15 participants compared 20 pairs of animated avatars. Against CAP4D, EDGAR was chosen in 87.33 percent of choices for animation quality, 91.33 percent for identity preservation and 96.67 percent for overall preference. Against CAP4D with SDEdit, the shares were 94.67, 98.0 and 98.0 percent.

The authors also list limits. Severe structural errors and areas never seen by the camera can survive refinement. Mouth interiors and translucent appearance remain hard. Temporal stability improved for two of the three methods but got worse for GaussianAvatars.

## Why it matters

Blur, stretched features and flicker are among the visible signs that a face on screen is a reconstruction. A repair model that learns from simulated failures targets exactly those artifacts. The user study measured preference and identity preservation, not whether viewers could tell a refined avatar from real footage. The limitations section covers technical failures and offers no analysis of consent or misuse.

## Sources

- [arXiv: EDGAR: Efficient Diffusion-Driven Gaussian Avatar Refinement via Synthetic Failure](https://arxiv.org/abs/2611.07909v1), 5 November 2026
- [Yun, Bang, Koo, Noh: EDGAR (PDF)](https://arxiv.org/pdf/2611.07909v1), 5 November 2026
- [arXiv: Graphics, new submissions](https://arxiv.org/catchup/cs.GR/2026-11-06), 6 November 2026
- [Crossref: ACM Transactions on Graphics record](https://api.crossref.org/works/10.1145/3864021), 25 November 2026

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
