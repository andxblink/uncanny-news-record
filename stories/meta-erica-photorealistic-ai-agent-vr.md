# Meta tests a photorealistic AI agent that turns to face people in VR

Most of 20 testers liked the full version of Meta's Erica best, but the study could not show that it beat the same agent on a flat panel.

Meta researchers have built Erica, an AI agent with a photorealistic full body that holds a spoken conversation in virtual reality and turns toward the person as they walk around. In a test with 20 people, 11 ranked the complete version first. But the study could not show that it beat the same agent shown on a flat panel.

The work is described in a [preprint on arXiv](https://arxiv.org/abs/2612.41148), a paper shared before peer review. Erica is a research system, and the paper announces no product. The authors' [project page](https://vasuagrawal.com/publications/ierica/) says a live conversation runs on six powerful graphics processors in the cloud. Only one renders the picture, which is streamed to a Meta Quest 3 headset.

## Six versions of one agent

According to the [full paper](https://arxiv.org/pdf/2612.41148), each tester tried six versions in VR, for up to two minutes each:

- a voice with no body
- the agent on a flat panel
- a moving face on a frozen body
- a moving face and body
- the same, with the agent also turning toward the tester
- the full version, which also keeps the head pointed at the tester

The voice always came first, which the authors list among the study's limits. The other five followed in random order. The testers were chosen only because they were available, and none was directly affiliated with the project. Twelve reported a lot of experience with VR. The paper does not give their ages or genders, or say whether they work for Meta.

## What the rankings show

Testers ranked the versions from best to worst, so lower averages are better. The [full version averaged 2.15](https://arxiv.org/pdf/2612.41148), the flat panel 3.45, the frozen body 4.45 and the voice 4.55.

The full version's lead over the voice and the frozen body was statistically significant, meaning chance alone is an unlikely explanation. So was the same lead of the version that turns without keeping its head on the tester. The full version's lead over the flat panel was not. Nor were the differences among the three versions with a moving body. The authors call their study too small to settle those comparisons.

On a five-step scale for naturalness, the full version averaged 2.90 out of 5, the highest of the six but just below the middle option, "neither unnatural or natural". The paper reports no significance test for such scores. Some testers [found the motion "uncanny"](https://vasuagrawal.com/publications/ierica/). Keeping the agent's head pointed at them could feel "a bit too much".

## Slow to answer, blind to gestures

In a separate 30-minute measurement with looped recorded speech, the [median delay](https://arxiv.org/pdf/2612.41148) over 31 replies was 1.6 seconds, not counting the last step to the headset. Half took longer, half were quicker. The authors compare that with a gap of about 0.2 seconds between human speakers. Erica follows the tester's position but cannot see gestures. Only her head and torso turn, because the system does not control her gaze.

## Whose body and voice?

Each such avatar is modelled on one person, [filmed in a dome](https://arxiv.org/pdf/2612.41148) with 265 to 442 cameras. Our earlier story on [Meta's Ava-256 dataset](https://uncanny.news/stories/meta-ava-256-dome-and-headset-capture) describes dome recordings of 256 people. Erica's voice imitates a sample recording.

The paper does not say whose body or voice Erica has, or what anyone agreed to. On disclosure in general, the authors propose a future test of whether people can tell such an agent from a human controlling the same avatar. Outside that test, they write, agents "must disclose they are AI and obtain consent".

## Sources

- [Agrawal et al., arXiv: I, ERICA: Intelligent Embodied Real-time Interactive Codec Agents (abstract page)](https://arxiv.org/abs/2612.41148), submitted 10 December 2026
- [Agrawal et al., arXiv: full paper (PDF)](https://arxiv.org/pdf/2612.41148), 10 December 2026
- [Vasu Agrawal: I, ERICA project page](https://vasuagrawal.com/publications/ierica/), 11 December 2026

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
