# USTC method builds try-on avatars with simulated cloth from a single camera

A TVCG paper rebuilds a person and their clothes as separate layers from one video or photo, so garments can be swapped and simulated as cloth.

Researchers at the University of Science and Technology of China report a method that turns a single video, or even a single photo, of a person into an animatable 3D avatar whose clothes are a separate layer that can be swapped and moved by a cloth simulator. The paper, [Single Camera based Simulation and Try-on Ready Avatar Modeling](https://arxiv.org/abs/2610.34223v1), is by Honghu Chen, Bo Peng, Jun Xiang, Jingtao Zhou, Xujing Chen and Juyong Zhang. The authors posted it to arXiv on 25 October 2026 and note that it has been accepted by IEEE Transactions on Visualization and Computer Graphics, where [Crossref](https://api.crossref.org/works/10.1109/tvcg.2026.3747982) lists it under the same title.

## Two layers instead of one

According to the [paper](https://arxiv.org/pdf/2610.34223v1), most existing methods that rebuild a person from one camera treat body and clothing as a single layer. That makes it hard to change outfits or to show loose garments such as skirts in poses the camera never saw. The new method models the garment as a mesh over a separate underlying body and renders both with 3D Gaussian splatting.

A single camera also leaves parts of the body and clothes unseen. The authors fill those gaps with frames from a 2D video generation model, chosen in their experiments to be Viggle. Because generated frames drift from one another, the method separates the drift into geometric differences, handled by re-tracking the pose, and appearance differences such as lighting, which it aligns. A pre-trained neural cloth simulator then moves the garment when the avatar is animated or dressed in another person's reconstructed clothes.

## What the paper reports

The authors say no public real-world dataset exists for judging virtual try-on from a single camera, so they tested on five subjects from three existing capture datasets. They report the best scores on all three image-quality metrics against the compared methods, both from video and from a single image.

In a user study with 49 valid questionnaires, each participant compared seven novel-pose sequences against one baseline, iHuman. The new method was preferred in 332 of 343 judgments for clarity, or 96.8 percent, and in 334 of 341 judgments for the accuracy of moving clothing, or 97.9 percent.

Training takes about 10 hours on one NVIDIA RTX 3090 graphics card for a standard sequence, plus about an hour to fit cloth parameters when the input is a video. Animation and simulation then run at about 4 frames per second.

## Limits and why it matters

The authors list limits. Errors in the off-the-shelf tools for pose, segmentation or generation can carry into the avatar, and their alignment step "cannot fully correct semantically incorrect hallucinations in completely unseen regions". The fitted cloth physics is not guaranteed to match the real fabric, and layered outfits can show garments passing through each other.

That matters for anyone judging such an avatar. Its back, underarms or the body under a garment may be a generated guess rather than something the camera recorded, even when the result looks consistent from every angle.

## Sources

- [arXiv: Single Camera based Simulation and Try-on Ready Avatar Modeling](https://arxiv.org/abs/2610.34223v1), 25 October 2026
- [Chen et al.: Single Camera based Simulation and Try-on Ready Avatar Modeling (PDF)](https://arxiv.org/pdf/2610.34223v1), 25 October 2026
- [Crossref: IEEE TVCG record for the paper](https://api.crossref.org/works/10.1109/tvcg.2026.3747982), 2026

*This post was written with AI. Every claim was checked against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
