# Google releases a preview of GNM Body, an open 3D model of the whole human body

Google's GNM Body preview is an openly licensed 3D model of the body, face and hands, but bent joints may look unnatural and no paper of its own backs it yet.

Google has published a preview of GNM Body, a 3D model of the full human body, hands and face that developers can download and use under the Apache 2.0 licence. The model file was added to the [Hugging Face page for GNM version 4](https://huggingface.co/google/gnm-v4), a site that hosts AI models for download, on 21 December 2026, its [file history](https://huggingface.co/google/gnm-v4/commits/main) shows. Later that day the [GNM repository](https://github.com/google/GNM/commits/main) added the code that lets its software load the new file, and then the guide.

GNM, short for Generative aNthropometric Model, is what researchers call a parametric human model: a template body in 3D whose shape, face and pose change when a list of numbers changes. The [GNM Head report](https://arxiv.org/abs/2607.23687) says parametric models of the head are used for animation, rendering and 3D reconstruction, and increasingly to steer AI image generators. Google's licence permits research and commercial use, [according to its model card](https://huggingface.co/google/gnm-v4).

## What the body preview contains

The [GNM Body guide](https://github.com/google/GNM/blob/main/gnm/shape/README_BODY.md) describes one mesh, a 3D surface built from connected points, with 37,105 points covering the skin of the body and hands, the eyeballs, the teeth and gums, and the tongue. It has 930 controls in all: 352 for what a person looks like, such as bone lengths, build, face, teeth and hands, 383 for facial expressions and 195 for pose and position. A skeleton of 64 joints drives the pose, helped by 24 extra joints that keep arms and legs from twisting flat. The output is bare geometry: no hair, clothing or skin texture.

This is a preview with a stated gap. It ships without trained pose correctives, the learned adjustments that keep skin looking natural when a joint bends. Instead the skin simply follows the bones, and the guide warns that extreme bends may lose volume or let surfaces pass through each other. The [GNM Body project page](https://google.github.io/GNM/body/index.html) says the correctives will come in a future release without changing how developers call the model.

## Body is not the head model

GNM Head, the earlier part of the project, is a separate model of the head, neck, eyes, teeth and tongue, described in a [technical report on arXiv](https://arxiv.org/abs/2607.23687) first submitted on 26 July 2026. The two share the same 383 facial expression controls, so an expression made for one works on the other. Their identity controls differ: Google's [model card](https://huggingface.co/google/gnm-v4) says head identity numbers cannot be used with the body model. The [repository overview](https://github.com/google/GNM) links that report for the head only, and the body guide cites no paper of its own.

## Claims to weigh

Google calls GNM "state-of-the-art" and says the project "strives to be the most accurate and complete 3D parametric human model", in its [repository overview](https://github.com/google/GNM). The body guide publishes no accuracy comparison with other body models, so there is no published evidence for that claim about the body so far.

The [GNM Body guide](https://github.com/google/GNM/blob/main/gnm/shape/README_BODY.md) says the scans behind the model were collected with participant consent and that membership inference tests, which check whether a model gives away the people it learned from, "verify the non-identifying nature" of the release. It does not publish those test results. It also says the training data came from adult groups mainly in North America and Europe and does not reflect full global diversity.

## Sources

- [Hugging Face: google/gnm-v4 model card](https://huggingface.co/google/gnm-v4), updated 21 December 2026
- [Hugging Face: google/gnm-v4 file history](https://huggingface.co/google/gnm-v4/commits/main), 21 December 2026
- [GitHub: google/GNM commit history](https://github.com/google/GNM/commits/main), 21 December 2026
- [GitHub: GNM Body guide](https://github.com/google/GNM/blob/main/gnm/shape/README_BODY.md), 21 December 2026
- [GitHub: GNM repository overview](https://github.com/google/GNM), 21 December 2026
- [Google: GNM Body project page](https://google.github.io/GNM/body/index.html), 21 December 2026
- [arXiv: GNM Head: A Generative aNthropometric Model of the human head](https://arxiv.org/abs/2607.23687), 26 July 2026

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
