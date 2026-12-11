# ZARA preprint builds a relightable, animatable 3D avatar from one photo

A preprint reports a feed-forward model that turns a single image into a 3D avatar with material maps, so it can be posed and lit anew in about 21 seconds.

A preprint submitted to arXiv on 7 November 2026 describes ZARA, a model that reconstructs a full-body 3D avatar from a single image and separates the person's surface materials from the lighting in that image, so the avatar can be animated and then lit under new conditions. The paper, [ZARA: Zero-shot Animatable and Relightable 3D Avatar reconstruction from a single image](https://arxiv.org/abs/2611.10562v1), is by Yixiao Chen, Dongdong Weng, Chengfeng Zhao, Tao Gong, Zhihe Zhao, Zhe Zhu, Yue Liu and Yuan Liu. It is an arXiv preprint with no journal reference.

## The problem

Fast single-image avatar models already exist, but according to the [paper](https://arxiv.org/pdf/2611.10562v1) their appearance stays "entangled with the illumination" of the source photo. A shadow or a warm lamp is baked into the skin and clothes, which makes the avatar look wrong once it is placed in a different scene. Methods that do recover relightable materials typically need video of one specific person and hours of optimisation for that individual.

ZARA predicts, for each of the small 3D Gaussian points that make up the avatar, physically based attributes such as albedo (base colour), roughness and surface normals. Because few human datasets contain ground-truth material maps, the authors trained on estimated "pseudo-material" labels. They added a face-specific regularisation step, MatFace, because those estimated labels were unreliable around the face.

## What the paper reports

Training used about 1.8 million frames, drawn from scanned and multi-view human datasets and from online human videos collected for an earlier project, and took about seven days on eight NVIDIA H200 GPUs.

On a single H200, the authors report a runtime of 21.05 seconds per sample, against 101.70 and 97.23 seconds for two baselines they built by combining existing single-image avatar models with a video relighting model. The two person-specific methods used for reference needed 2.3 and 6.6 hours. The paper states that ZARA beat the two single-image baselines on every reported metric. Against the person-specific methods, it reports comparable results on a synthetic test set and better results on three image-quality measures on the scanned set. Both person-specific methods recovered surface normals more accurately on the synthetic set. On the scanned set, one of them did, with a mean angular error of 9.521 degrees against 13.703 for ZARA, while the other trailed at 17.785.

The authors list two limits. Errors in the estimated material labels carry through to the avatar and become more visible under new lighting. Their rendering model also does not simulate subsurface scattering, the way light passes into skin, which they describe as important for its soft, translucent look.

## Why it matters

Lighting that does not match the scene can give away a digital human even when its shape is right. A model that strips the original light from a single photo lowers the effort needed to place a copy of someone into new scenes. The paper does not test whether viewers find such copies convincing. The paper also shows direct editing of the recovered materials, such as changing garment colours. It trains and tests on real human imagery, including online videos, but offers no discussion of consent.

## Sources

- [arXiv: ZARA: Zero-shot Animatable and Relightable 3D Avatar reconstruction from a single image](https://arxiv.org/abs/2611.10562v1), 7 November 2026
- [Chen et al.: ZARA (PDF)](https://arxiv.org/pdf/2611.10562v1), 7 November 2026

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
