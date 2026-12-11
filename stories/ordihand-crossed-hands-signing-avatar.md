# Signing avatars can mix up which hand is in front, and a preprint tries a fix

OrdiHand-GS targets crossed hands in sign language avatars. On 365 overlap frames, wrist-order accuracy rose from 32.9% to 77.3% in the authors' tests.

When a sign language avatar crosses one hand over the other, the tracking that drives it can get the order of the hands wrong. A preprint by Mingxuan Ma and Ronglai Zuo, [posted to arXiv on 24 November 2026](https://arxiv.org/abs/2611.33465v1), describes a method called OrdiHand-GS that is meant to correct this, and reports that it raised the rate of correctly ordered wrists from 32.9% to 77.3% in the authors' comparison. A [project page](https://mmxmichelle.github.io/OrdiHand-GS/) accompanies the paper.

## Two problems when hands overlap

Signing avatars, which the authors also call digital signers, are animated virtual people that present sign language. The [abstract](https://arxiv.org/abs/2611.33465v1) notes that how good they look and how well they can be understood depend mostly on the hands.

The authors name two failures when the hands overlap. First, tracking from a single camera cannot easily tell depth order: either hand could be the nearer one and still match the same points in the flat image. On 365 annotated frames with overlapping hands from the How2Sign dataset, the original tracker put the wrists in the right order no better than chance. Second, even once the geometry is fixed, the rendered hands stay blurry.

## How the method works

For depth order, two signals are combined: relative depth estimated from the video and how large each hand appears. Each casts a weighted vote on which hand is in front, and either can hold back when it is unsure. That decision then constrains the tracking step. For the blur, a separate component adjusts the positions of the Gaussian elements tied to the hands, while the rest of the avatar model and its renderer stay unchanged. The team built the framework on an existing avatar system named GUAVA.

## Results in the paper

Compared with the same refinement run without the depth-order constraint, wrist-order accuracy rose from 32.9% to 77.3%. The cost was 0.39 pixels of reprojection error. A control using randomly chosen signs produced no gain in balanced accuracy. A factorial evaluation with two factors at two levels credited most of the improvement in rendered hand interactions to the tracking stage, with a smaller extra gain from the hand adjustment.

## Limits of the evidence

These are measurements of tracking under the conditions the authors tested. The figures describe whether the wrists were ordered correctly, not whether signs were recognised. The abstract does not report a test in which Deaf signers translated or rated the avatar's signing, so it does not show whether the change makes the avatar easier to understand.

## Sources

- [arXiv: Ma and Zuo on depth-order tracking and hand refinement for signing avatars](https://arxiv.org/abs/2611.33465v1), 24 November 2026
- [Project page: OrdiHand-GS](https://mmxmichelle.github.io/OrdiHand-GS/)

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
