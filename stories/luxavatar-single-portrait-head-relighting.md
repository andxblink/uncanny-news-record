# Preprint describes a head avatar that can be relit from a single portrait

LuxAvatar animates a head from one photo and changes its lighting, view and pose. Its authors report gains over earlier methods in their own tests.

A team of six researchers has posted a preprint describing LuxAvatar, a system that turns one portrait photo into an animated head whose pose, viewing angle and lighting can all be changed. [Version 1 of the paper went up on arXiv on 25 November 2026](https://arxiv.org/abs/2611.34940v1). The authors are Yipengjing Sun, Chenyang Wang, Boyao Zhou, Jiapeng Zhu, Ka Leong Cheng and Shengping Zhang. A [project page](https://sypj-98.github.io/luxavatar/) accompanies the paper.

## Two stages: a 3D stand-in, then a shader

According to the [abstract](https://arxiv.org/abs/2611.34940v1), the work splits into two parts. The first is a three-dimensional proxy of the head built from Gaussians. It keeps the underlying shape apart from surface properties such as reflectance, and it can be deformed as the head moves. Rendering that proxy produces a set of intermediate image layers for each frame.

The second part is a neural shader that takes those layers and produces the final shaded frames under a chosen light. Rather than computing light physically, it treats rendering as a video diffusion task. To make it fast enough to stream, the team distilled a pretrained relighting model, one that works over many steps and looks both forward and backward in time, into a shader that needs two steps per chunk of frames. It streams those chunks using the current inputs and a cache of earlier ones, without waiting for frames that come later. They also assembled a mixed dataset of relit heads to fine-tune the shader for faces.

## What the authors report

The authors write that in their experiments the system allowed real-time, 3D-controllable animation and relighting of portraits. They say it beat state-of-the-art methods on visual fidelity, control of motion and accuracy of lighting.

## Why it is relevant

The paper targets a specific gap: putting new light on a moving face that was generated from one picture. Whether that makes the result more convincing to people watching it is a separate question, and the paper's abstract does not test it.

## Limits of the evidence

The comparison is the authors' own technical evaluation in a preprint. The abstract does not report a frame rate, and it gives no rating from people on how human or natural the results look. It also does not show how the system performs in a live video call. The real-time claim is the authors' description, and no figure in the abstract backs it up.

## Sources

- [arXiv: Sun and colleagues on real-time relightable head avatars from one portrait](https://arxiv.org/abs/2611.34940v1), 25 November 2026
- [Project page: LuxAvatar](https://sypj-98.github.io/luxavatar/)

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
