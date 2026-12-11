# ARG-Avatar paper builds 3D body avatars from a few photos with 68M trainable parameters

Carnegie Mellon researchers report a model with 68M trainable parameters that builds animatable 3D avatars from six photos in 2.3 seconds.

Researchers at Carnegie Mellon University's Robotics Institute report a way to turn a handful of casual photos or video frames of a person into a full-body 3D avatar that can be posed and animated, using far fewer trainable parameters and less training compute than recent systems. The preprint, [ARG-Avatar: Animation-Rendering Guidance for Efficient Feedforward Avatar Reconstruction](https://arxiv.org/abs/2611.22207v1), by Jianjin Xu, Soham Dasgupta and Fernando De la Torre, was submitted to arXiv as a preprint on 17 November 2026. Xu presented ARG-Avatar, including its 68 million trainable parameters, in a [Robotics Institute talk](https://www.ri.cmu.edu/event/ri-phd-speaking-qual-jianjin-xu/) on 30 September 2026.

## The question behind it

Feedforward methods predict an avatar in a single pass through a network, which takes seconds rather than the tens of minutes or hours that per-person fitting can need. According to the [paper](https://arxiv.org/pdf/2611.22207v1), recent systems in this group have relied on scale: one comparison system, IDOL, was trained on 102,000 sequences, and the LHM series on about 300,000 internal videos. The authors ask whether that growth is necessary.

Their answer is to stop making the network learn geometry it could be given. Each avatar element is attached to a known body template and moved with it, so the system can compute where that element will appear in an image after it is animated and rendered. Two components, which the authors call FACRoPE and Intermediate Token Rendering, use that information to steer the model's attention to the matching image patches.

## What the paper reports

ARG-Avatar has 68 million trainable parameters, against 609 million for LHM++, the strongest baseline in the comparison. It was trained only on public datasets, 64,142 sequences from 6,821 subjects, in about 125 H100-equivalent GPU-hours. The paper lists 1,695 H100-equivalent GPU-hours for LHM++, converted from its training on A100 GPUs.

With six input views, the authors report a PSNR of 30.82 dB on NeuMan, a benchmark not used in training, against 28.09 dB for LHM++. PSNR is a pixel-level measure of how closely rendered images match real ones. The authors report that the method beat all compared baselines on every dataset when given two or more input images. Six-view reconstruction took 2.3 seconds, against 14.2 seconds for LHM++.

The paper also shows where the method is weaker. With a single input image, its NeuMan score of 27.02 dB is below the 27.71 dB the authors measured for LHM++. They say this is expected because the model is not trained to fill in regions the camera never saw, and they argue that users in practice can capture several photos with a smartphone.

## Why it matters

The authors frame low-cost avatar creation as a route to virtual spaces in which anyone can appear as a personalised 3D reconstruction of themselves. Their claim is about efficiency rather than a new level of realism: comparable or better image scores from a fraction of the trainable parameters. Counting a frozen backbone it reuses, ARG-Avatar has 908 million parameters in total, against 939 million for LHM++.

The results come from the authors' own evaluation. For the baselines they used a different pose tracker than for their own model, and they report that their re-run of LHM++ closely matched the figures in its original paper. The paper does not include a viewer study of how lifelike the avatars appear, and it does not address consent for reconstructing a person from photos.

## Sources

- [arXiv: ARG-Avatar: Animation-Rendering Guidance for Efficient Feedforward Avatar Reconstruction](https://arxiv.org/abs/2611.22207v1), submitted 17 November 2026
- [Xu, Dasgupta, De la Torre: ARG-Avatar (PDF)](https://arxiv.org/pdf/2611.22207v1), submitted 17 November 2026
- [Carnegie Mellon Robotics Institute: RI PhD Speaking Qual, Jianjin Xu](https://www.ri.cmu.edu/event/ri-phd-speaking-qual-jianjin-xu/), 30 September 2026

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
