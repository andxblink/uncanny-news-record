# Visual-effects preprint asks viewers whether a swapped face resembles its target

MYSTIQUE moves a person's identity onto a face in another image. Raters judged its output closer to the target than the specialist methods it was compared with, though a general image model beat it.

A preprint posted to arXiv on 24 November 2026 describes MYSTIQUE, a method for visual effects that places one person's identity on the face in another image while keeping that image's expression, lighting, pose and scene. In a user study reported in [the paper](https://arxiv.org/html/2611.32232v1), raters judged its results as more like the intended person than the results of each specialist identity-transfer method it was compared with. Against GPT-Image, a general image model, MYSTIQUE lost: GPT-Image won 62.6 percent of the head-to-head likeness trials. The authors are Shihan Cheng, David Hyde, Junting Deng, Michael Bao, Paul Debevec, Roshni Cooper and Soshi Shimada.

## The problem it addresses

In identity transfer, a driving image supplies the performance and the setting, and the target supplies who the face should be. Matching pairs of images to learn from are rarely available, the [abstract](https://arxiv.org/abs/2611.32232v1) explains, so many methods are trained to rebuild an image from itself. That lets a model take a shortcut and copy who the person is straight from the driving image. When the driving image later shows somebody else, traces of that person leak into the result.

The authors observe that this leak can come through any input that looks at the driving image. MYSTIQUE, which is based on diffusion, therefore draws identity only from several photos of the target, while expression, lighting and the scene each enter through their own channel.

## Keeping identity apart

Training happens in several stages, with measures at each input meant to stop identity from slipping through. These include a random block mask whose edges do not follow the outline of the face, a self-augmentation step that changes the shape of the face fed in for expression but leaves the expression intact, and face randomization, which puts a different person into the inputs used for expression and light while the reference the model is scored against stays the driving image. When the model is used, the lighting input is also warped to the face shape produced in a first pass, which the authors say cuts down on face shape leaking in through lighting.

## How identity was measured

Because face-recognition scores and human judgments both have weaknesses, the team used both, plus face-shape measures on rendered faces whose shape was known in advance. According to the authors, no compared method matched the target's face shape as closely as MYSTIQUE. Its recognition score also rose by the largest margin when it was given additional photos of the target.

## Limits of the evidence

The human judgments were relative. Raters picked which of two results looked more like the target person, and separately which looked more realistic. Neither was a test of whether viewers took the images for real photographs, and it does not address consent. The abstract gives neither the number of raters nor an absolute preference rate, so the size of the advantage is not known from it.

## Sources

- [arXiv: Cheng and colleagues on few-shot face identity transfer that keeps the performance](https://arxiv.org/abs/2611.32232v1), 24 November 2026
- [arXiv full text, version 1, with the user study in supplement E](https://arxiv.org/html/2611.32232v1)

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
