# Avatar faces from text: models trained on each user's own labels ranked higher

Tokyo researchers let 21 people label avatar expressions in their own words. Models trained on those labels made faces they ranked higher.

When people sorted and named an avatar's expressions in their own words, a model trained on that work made faces from text that they ranked above those of an untuned model and of a version trained only on their first, unrefined labels. Atsuya Matsumoto and five colleagues at the University of Tokyo report the result in [Frontiers in Virtual Reality](https://www.frontiersin.org/journals/virtual-reality/articles/10.3389/frvir.2026.2033238/full). The paper was received on 18 October 2026, accepted on 19 November 2026 and published on 15 December 2026.

The problem they address is familiar from virtual reality: a headset covers much of the wearer's face, which makes it hard for a camera to copy their expression onto a cartoon-style avatar. The authors propose typed words such as "envy" instead, but note that the same emotion word can mean a different face to different people.

## How the study worked

The team rendered 1,000 faces of one licensed anime-style avatar with random eyebrow and eye settings. Each of 21 participants (10 women and 11 men, average age 24.6) sorted these faces into groups, named each group in their own words and moved borderline faces between groups until a full round brought no changes. That took 24.61 minutes on average. When participants named the same starting groups, their labels barely matched (Krippendorff's alpha of .067, a measure where 1 means full agreement), although the paper notes this counted only identical wording.

Each person's groups and labels were then used to fine-tune CLIP, a model that links text and images, and to train a small network that turns a word into eyebrow and eye settings. On a later day, the same participants saw faces made by five versions for 28 prompts each (27 for two people) and ranked them, with 1 as best. The mouth was hidden behind a black mask, because in VR it usually follows speech.

## What people chose

The full personalized model had a mean rank of 2.34 for how well the face matched the text. A version built from the participants' first, unrefined labels scored 2.92, the untuned model 3.81 and a baseline in which GPT-4o picked the settings 2.65. The full model also beat the first two on naturalness and attractiveness. An extra training rule the team added made no significant difference.

The edge over GPT-4o was narrow. It held for prompts taken from each participant's own labels, but not for basic emotions or for new words shared by all participants. Participants gave tied ranks in 379 of 586 trials, and when the authors scored ties another way, the overall lead over GPT-4o was no longer significant. In an exploratory word-by-word analysis, GPT-4o did better on "rest" and "success", the personalized model on "sad", "angry", "fear" and "pain".

The results also show how personal the faces were. On average, two participants' full models chose the same eyebrow and eye settings for only 5.4 percent of the 20 shared prompts. For the single GPT-4o setup used for everyone, the figure was 78 percent.

## Limits and funding

The authors list the limits themselves: one avatar, only the upper face, still images rather than animation, and 21 participants from a single site. Each participant judged only their own model and the shared baselines. The work was funded by the JST programmes ASPIRE and COI-NEXT and by Suntory Holdings, which the paper says had no role in the study design, analysis or writing.

## Sources

- [Frontiers in Virtual Reality: Have it your way: a human-in-the-loop framework for generating personalized avatar facial expressions from text](https://www.frontiersin.org/journals/virtual-reality/articles/10.3389/frvir.2026.2033238/full), 15 December 2026

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
