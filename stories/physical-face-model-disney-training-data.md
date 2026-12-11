# How Disney Research learned one physics-based face model from 336 people

A SIGGRAPH 2024 paper trained a generalized physical face model on 13,000 scans so new faces can be simulated from one scan or photo without manual setup.

Physics-based facial animation simulates skin, soft tissue and bone, so a face can respond to gravity, avoid collisions or show the effect of a changed jaw. It has usually been reserved for a few lead characters, because each face needs its own setup. A 2024 paper from DisneyResearch|Studios, ETH Zurich and the University of Wisconsin Madison describes one model trained on hundreds of people that can be fitted to a new face from a single 3D scan, or even a single image. [Learning a Generalized Physical Face Model From Data](https://studios.disneyresearch.com/2024/07/28/learning-a-generalized-physical-face-model-from-data/) is by Lingchen Yang, Gaspard Zoss, Prashanth Chandran, Markus Gross, Barbara Solenthaler, Eftychios Sifakis and Derek Bradley. It appeared in ACM Transactions on Graphics for SIGGRAPH 2024, with an online date of 19 July 2024 in its [Crossref record](https://api.crossref.org/works/10.1145/3658189). The same paper, by the same seven authors, had been submitted to [arXiv](https://arxiv.org/abs/2402.19477v1) on 29 February 2024.

## Why physical faces were rare

According to the [paper](https://studios.disneyresearch.com/app/uploads/2024/07/Learning-a-Generalized-Physical-Face-Model-From-Data-Paper.pdf), current data-driven methods infer muscle-like actuation from captured skin. They are "only tractable for a few hero characters in a production". Each character needs scanned and tracked skin, a fitted skeleton and the soft tissue between them, plus a neural network trained for that face with a slow finite-element simulation in the training loop. That made it impractical to learn one model across many people.

## What the team changed

The authors made two changes. They trained networks to produce deformations compatible with physical simulation without running the simulation during training, which made training fast and memory efficient. They also added a method that predicts each person's skin, bones and soft-tissue volume automatically.

Training used an existing dataset of 336 identities and 13,000 face scans. Because it held only skin, the bones were pre-fitted with a parametric skeletal model called SCULPTOR. Tests covered 28 unseen identities with 529 scans and five unseen performance sequences of about 10 seconds each.

Once fitted, the model offers animation controls, transfers performances between characters and supports physical effects. The project page lists collision avoidance, gravity, paralysis and bone reshaping. Per frame, fitting took about 7 seconds and the simulation about 2.6 seconds, measured on a system with one RTX A6000 GPU and a 16-core CPU. The paper does not say which processor ran each step.

## Limits

The paper notes that the team does not attempt to accurately model the inside of the mouth, partly because the training data does not track it well. The authors write that "there is no guarantee that the learned actuations are biologically accurate", especially for faces far from those in training. Because it favours generality, actor-specific detail may be lost, and it can struggle with non-human characters.

## Why it matters

A simulated face behaves like flesh over bone instead of a surface pushed into shape. The project page describes the old route as one that "often requires a skilled artist followed by lengthy network training". Replacing that with a single scan or image would let more digital humans, not only lead characters, carry that physical behaviour on screen.

## Sources

- [DisneyResearch|Studios: Learning a Generalized Physical Face Model From Data](https://studios.disneyresearch.com/2024/07/28/learning-a-generalized-physical-face-model-from-data/), 28 July 2024
- [Yang et al.: paper (PDF)](https://studios.disneyresearch.com/app/uploads/2024/07/Learning-a-Generalized-Physical-Face-Model-From-Data-Paper.pdf), July 2024
- [Crossref: ACM Transactions on Graphics record](https://api.crossref.org/works/10.1145/3658189), 19 July 2024
- [arXiv: Learning a Generalized Physical Face Model From Data](https://arxiv.org/abs/2402.19477v1), submitted 29 February 2024

*Correction, 10 December 2026. An earlier version showed a wax model of an opened heart, not the face muscles its image description named, and said the model does not attempt to simulate the inside of the mouth. The authors write that they do not attempt to model it accurately.*

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
