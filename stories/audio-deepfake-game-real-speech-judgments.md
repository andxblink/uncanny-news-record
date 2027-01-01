# Listeners in a deepfake game called real speech fake 37.4% of the time

Listeners recognized genuine speech 64.1% of the time in the May data and 62.6% in the expanded file, which includes all the original rounds.

Listeners in an online game mistook genuine speech for a fake in [8,901 of 23,798 rounds](https://huggingface.co/datasets/mueller91/human-perception-audio-deepfake-2026/blob/363e2862a2deec328812d18fa6877ea7e00b7a12/data.csv) with real recordings. That’s 37.4% of the time. In the other 14,897 rounds, they correctly recognized a human voice as real.

That puts the recognition rate for genuine speech at [62.6% in the expanded data](https://huggingface.co/datasets/mueller91/human-perception-audio-deepfake-2026/blob/363e2862a2deec328812d18fa6877ea7e00b7a12/data.csv) published on [1 January](https://huggingface.co/datasets/mueller91/human-perception-audio-deepfake-2026/commit/363e2862a2deec328812d18fa6877ea7e00b7a12). In the [original May file](https://huggingface.co/datasets/mueller91/human-perception-audio-deepfake-2026/blob/5b8c87d214b883ccd6df98e7516bcae6d5b2e539/data.csv), listeners got 7,767 of 12,117 such judgments right, or 64.1%.

The January file [keeps all 35,532 judgments in the May release and adds 34,968](https://huggingface.co/datasets/mueller91/human-perception-audio-deepfake-2026). It covers 3,500 online volunteers who played between February 2025 and December 2026. The tally compares each answer with the label on the clip and counts every row, including repeats. People who played more rounds carry more weight. These overlapping totals can’t tell us whether individual listeners got better or worse at recognizing real speech.

## What listeners heard

In a [May preprint](https://arxiv.org/pdf/2605.26136), Nicolas M. Müller and Wei Herng Choong describe a game in which volunteers heard one English clip at a time. They could replay it as often as they liked before choosing “real” or “fake”. The game then revealed the answer and showed how a computer had classified the same clip.

Players chose how long to play. To count in the [May analysis](https://arxiv.org/pdf/2605.26136), they had to complete at least five rounds. The researchers also required at least ten judgments per system used to make fakes. These systems turn written words into speech or change one voice into another. The [May study covered 138 systems](https://arxiv.org/pdf/2605.26136) and the [January update covers 169](https://huggingface.co/datasets/mueller91/human-perception-audio-deepfake-2026/commit/363e2862a2deec328812d18fa6877ea7e00b7a12).

According to the [preprint](https://arxiv.org/pdf/2605.26136), the game had a 50% chance of picking genuine speech each round. The published files show what listeners actually judged. Genuine speech made up [34.1% of rounds in the May file](https://huggingface.co/datasets/mueller91/human-perception-audio-deepfake-2026/blob/5b8c87d214b883ccd6df98e7516bcae6d5b2e539/data.csv) and [33.8% in the expanded file](https://huggingface.co/datasets/mueller91/human-perception-audio-deepfake-2026/blob/363e2862a2deec328812d18fa6877ea7e00b7a12/data.csv). Neither the paper nor the [update notes](https://huggingface.co/datasets/mueller91/human-perception-audio-deepfake-2026) explain why the share is so far below half.

## What a guess of “fake” was worth

In the [expanded file](https://huggingface.co/datasets/mueller91/human-perception-audio-deepfake-2026/blob/363e2862a2deec328812d18fa6877ea7e00b7a12/data.csv), listeners spotted 32,073 of 46,702 fakes, or 68.7%. They accepted the other 14,629 as real. In the [May file](https://huggingface.co/datasets/mueller91/human-perception-audio-deepfake-2026/blob/5b8c87d214b883ccd6df98e7516bcae6d5b2e539/data.csv), the count was 16,659 correct calls in 23,415 rounds with fakes. That works out to 71.1%, slightly below the [preprint’s 71.2%](https://arxiv.org/pdf/2605.26136). The reason for the difference is unclear.

With so many fakes in the [70,500 published rounds](https://huggingface.co/datasets/mueller91/human-perception-audio-deepfake-2026/blob/363e2862a2deec328812d18fa6877ea7e00b7a12/data.csv), answering “fake” every time would have earned a score of 66.2%. Listeners scored 66.6% overall, with 46,970 correct answers. Why a difference of just 268 correct answers? The 14,897 times listeners correctly chose “real” barely outnumbered the 14,629 times they made the same choice for a fake.

## Sources

- [Hugging Face: Refresh 70,500 judgments from 3,500 participants covering 169 systems](https://huggingface.co/datasets/mueller91/human-perception-audio-deepfake-2026/commit/363e2862a2deec328812d18fa6877ea7e00b7a12), 1 January 2027
- [Hugging Face: Human Audio Deepfake Perception 2026, expanded data.csv](https://huggingface.co/datasets/mueller91/human-perception-audio-deepfake-2026/blob/363e2862a2deec328812d18fa6877ea7e00b7a12/data.csv), 1 January 2027
- [Hugging Face: Human Audio Deepfake Perception 2026, dataset notes](https://huggingface.co/datasets/mueller91/human-perception-audio-deepfake-2026), updated 1 January 2027
- [arXiv: Eroding Trust in Real Speech: A Large-Scale Study of Human Audio Deepfake Perception](https://arxiv.org/pdf/2605.26136), 21 May 2026
- [Hugging Face: Human Audio Deepfake Perception 2026, original data.csv](https://huggingface.co/datasets/mueller91/human-perception-audio-deepfake-2026/blob/5b8c87d214b883ccd6df98e7516bcae6d5b2e539/data.csv), 21 May 2026

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
