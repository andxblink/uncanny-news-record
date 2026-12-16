# One video or photo becomes a try-on avatar with clothes that move as cloth

A TVCG paper rebuilds a person and their clothes as separate layers from one camera, then fills unseen areas with AI-generated video frames.

A short video of a person, or a single photo, is enough to build a moving 3D avatar whose clothes can be taken off and put on another avatar, according to a paper by six researchers at the University of Science and Technology of China. The garment is kept as its own layer over the body and is moved by a cloth simulator, so a skirt swings when the legs move instead of being dragged along with them. Parts the camera never saw are filled in with frames from an AI video generator. The paper, [Single Camera based Simulation and Try-on Ready Avatar Modeling](https://arxiv.org/abs/2610.34223v1), by Honghu Chen, Bo Peng, Jun Xiang, Jingtao Zhou, Xujing Chen and Juyong Zhang, was posted to arXiv on 25 October 2026. Its arXiv listing says it has been accepted by IEEE Transactions on Visualization and Computer Graphics, which lists it under the [same title](https://doi.org/10.1109/tvcg.2026.3747982).

## Body and garment as two layers

The [paper](https://arxiv.org/pdf/2610.34223v1) says most methods that rebuild a person from one camera treat body and clothing as a single surface. That makes outfits hard to swap and makes loose clothes such as skirts look wrong in poses the input never showed. The new method builds two meshes, wire-frame shapes for the body and for the garment, and covers them with small flat, coloured discs that are rendered into the final image.

One camera leaves parts of the body and clothes unseen, such as the back. The authors fill those gaps with video frames made by a generator that animates the input person into new poses. After comparing several, they used Viggle, an online AI video tool. Generated frames do not match each other exactly, so the method treats differences in pose and shape separately from differences in colour and lighting, and corrects each. A cloth simulator trained in advance, called ContourCraft, then moves the garment when the avatar is animated or dressed in clothes taken from another person.

## What the authors report

The authors write that no public real-world dataset exists for testing virtual try-on from a single camera. They used five people from three existing public datasets of filmed people, two of them wearing skirts. Against two other methods working from video, iHuman and PICA, theirs scored best on all three image-quality measures they used, which compare rendered frames with real ones. From a single photo it also beat the two methods it was compared with on all measures.

In a user study with 49 valid questionnaires, each participant watched seven pairs of animations in new poses, one made with this method and one with iHuman. The paper does not say who the participants were. The new method was preferred in 332 of 343 judgments for clarity, or 96.79 percent, and in 334 of 341 judgments for how accurately the clothes moved, or 97.95 percent.

Training takes about 10 hours on one NVIDIA RTX 3090 graphics card for a standard sequence, plus about an hour to fit the cloth's physical settings when the input is a video. Animation with simulation then runs at about 4 frames per second.

## Limits and why it matters

The authors list limits. Errors from the ready-made tools used to estimate pose, to separate clothes from body or to generate unseen views can carry into the avatar, and their alignment step "cannot fully correct semantically incorrect hallucinations in completely unseen regions". The fitted cloth behaviour is not guaranteed to match the real fabric, and outfits with several layers can show garments passing through each other.

For anyone judging such an avatar, that means its back, or the body under a garment, may be a generated guess rather than something a camera recorded, even when it looks consistent from every angle.

## Sources

- [arXiv: Single Camera based Simulation and Try-on Ready Avatar Modeling](https://arxiv.org/abs/2610.34223v1), 25 October 2026
- [Chen et al.: Single Camera based Simulation and Try-on Ready Avatar Modeling (PDF)](https://arxiv.org/pdf/2610.34223v1), 25 October 2026
- [IEEE Transactions on Visualization and Computer Graphics: Single Camera based Simulation and Try-on Ready Avatar Modeling](https://doi.org/10.1109/tvcg.2026.3747982), 2026

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
