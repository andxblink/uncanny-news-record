# Players in an audio deepfake game called real speech fake 37.4% of the time

In 70,500 rounds of a listening game, players spotted 68.7% of the fakes and correctly recognized genuine speech 62.6% of the time.

When an online listening game played genuine speech, players called it fake 37.4% of the time. The [1 January update](https://huggingface.co/datasets/mueller91/human-perception-audio-deepfake-2026/commit/363e2862a2deec328812d18fa6877ea7e00b7a12) to the game’s public data brings the tally to 70,500 judgments. In [23,798 rounds with real speech](https://huggingface.co/datasets/mueller91/human-perception-audio-deepfake-2026/blob/363e2862a2deec328812d18fa6877ea7e00b7a12/data.csv), listeners got 14,897 right and rejected the recording as fake in the other 8,901.

Players made more mistakes in the other direction, accepting [14,629 fakes as real](https://huggingface.co/datasets/mueller91/human-perception-audio-deepfake-2026/blob/363e2862a2deec328812d18fa6877ea7e00b7a12/data.csv). They had many more chances to make that mistake, though. The game records include 46,702 rounds with fake speech, almost twice as many as with genuine speech. Listeners spotted 32,073 of those fakes, or 68.7%. They recognized genuine speech at a lower rate, 62.6%.

## What the overall score hides

Across [all the rounds](https://huggingface.co/datasets/mueller91/human-perception-audio-deepfake-2026/blob/363e2862a2deec328812d18fa6877ea7e00b7a12/data.csv), players gave 46,970 correct answers, or 66.6%. Consider what would happen if someone answered “fake” every time. On this particular mix of clips, that would earn 46,702 correct answers, or 66.2%, while missing every genuine recording.

Why so close? Compared with always guessing “fake”, players gained a correct answer each time they recognized genuine speech and lost one each time a fake fooled them. The [difference between those counts](https://huggingface.co/datasets/mueller91/human-perception-audio-deepfake-2026/blob/363e2862a2deec328812d18fa6877ea7e00b7a12/data.csv) comes to 268 correct answers in the players’ favor.

In a [May preprint](https://arxiv.org/pdf/2605.26136), Nicolas M. Müller and Wei Herng Choong describe how the game worked. Players heard one English clip at a time and could replay it before deciding. After each choice they saw the correct answer and what a computer program had guessed. When players found one system’s fakes easy to spot, the game became less likely to pick that system again.

## What changed in January

The [expanded file](https://huggingface.co/datasets/mueller91/human-perception-audio-deepfake-2026/blob/363e2862a2deec328812d18fa6877ea7e00b7a12/data.csv) keeps all 35,532 judgments from the [May release](https://huggingface.co/datasets/mueller91/human-perception-audio-deepfake-2026/blob/5b8c87d214b883ccd6df98e7516bcae6d5b2e539/data.csv) and adds 34,968. The [researchers’ notes](https://huggingface.co/datasets/mueller91/human-perception-audio-deepfake-2026) say the data cover 3,500 pseudonymous participants from February 2025 through December 2026. The number of systems that generated speech from text or changed one voice into another grew from [138 in the preprint](https://arxiv.org/pdf/2605.26136) to [169 in the update](https://huggingface.co/datasets/mueller91/human-perception-audio-deepfake-2026/commit/363e2862a2deec328812d18fa6877ea7e00b7a12).

The tally counts [each row, including repeats](https://huggingface.co/datasets/mueller91/human-perception-audio-deepfake-2026), and compares the player’s answer with the recorded label for the clip. For the [May file alone](https://huggingface.co/datasets/mueller91/human-perception-audio-deepfake-2026/blob/5b8c87d214b883ccd6df98e7516bcae6d5b2e539/data.csv), that gives 16,659 correct answers in 23,415 rounds with fakes, or 71.1%. The [preprint reports 71.2%](https://arxiv.org/pdf/2605.26136). The reason for the small difference is unclear.

The [players volunteered online](https://huggingface.co/datasets/mueller91/human-perception-audio-deepfake-2026) and could play [as many rounds as they liked](https://arxiv.org/pdf/2605.26136). Frequent players therefore had more influence on the overall score. The results describe these volunteers’ decisions on English clips. With so many rounds in common and a different mix of systems, the two totals cannot tell us whether individual listeners got worse at recognizing real speech.

## Sources

- [Hugging Face: Refresh 70,500 judgments from 3,500 participants covering 169 systems](https://huggingface.co/datasets/mueller91/human-perception-audio-deepfake-2026/commit/363e2862a2deec328812d18fa6877ea7e00b7a12), 1 January 2027
- [Hugging Face: Human Audio Deepfake Perception 2026, expanded data.csv](https://huggingface.co/datasets/mueller91/human-perception-audio-deepfake-2026/blob/363e2862a2deec328812d18fa6877ea7e00b7a12/data.csv), 1 January 2027
- [Hugging Face: Human Audio Deepfake Perception 2026, dataset notes](https://huggingface.co/datasets/mueller91/human-perception-audio-deepfake-2026), updated 1 January 2027
- [arXiv: Eroding Trust in Real Speech: A Large-Scale Study of Human Audio Deepfake Perception](https://arxiv.org/pdf/2605.26136), 21 May 2026
- [Hugging Face: Human Audio Deepfake Perception 2026, original data.csv](https://huggingface.co/datasets/mueller91/human-perception-audio-deepfake-2026/blob/5b8c87d214b883ccd6df98e7516bcae6d5b2e539/data.csv), 21 May 2026

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
