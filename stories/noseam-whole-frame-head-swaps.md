# Deepfake detectors miss most whole-frame head swaps in the NoSeam preprint

Four leading detectors caught 67.2% of pasted-in head swaps but 21.9% of swaps made by regenerating the whole frame, a new benchmark reports.

Deepfake detectors that reliably catch a face or head pasted into a real video miss most head swaps made by newer editors that regenerate the entire frame, according to [NoSeam: Exposing a Detection Gap in Whole-Frame Person Editing](https://arxiv.org/abs/2612.22751), a preprint posted on arXiv on 14 December 2026. The four strongest detectors in the test caught 67.2% of pasted-in head swaps but only 21.9% of whole-frame ones.

The six authors are from the Mohamed bin Zayed University of Artificial Intelligence, United Arab Emirates University and Sun Yat-sen University.

## Two ways to swap a head

Most face-swap tools generate a new face or head and paste it into the real frame, leaving a seam. The paper calls this paste-back. Newer video editors, such as VACE and UniVideo, instead generate every pixel of every frame again from the real video and a reference person, so there is no seam.

[NoSeam](https://arxiv.org/html/2612.22751v1) has both kinds of editor change the same source videos toward the same reference people. Eight paste-back and eleven whole-frame methods took part, and 29 published detectors were scored against 10,051 real videos.

Detectors were set so that they wrongly flagged 1% of real videos. Recall is the share of fakes they then caught. The paper also reports AUC, a score that averages how well a detector separates real from fake across all possible thresholds.

## What it found

For the four detectors with the best paste-back scores, recall on head swaps fell from 67.2% for paste-back to 21.9% for whole-frame editing. On face swaps the drop was smaller, from 67.7% to 41.4%.

The lead chart, the paper's Figure 3, plots each detector's average AUC on whole-frame edits against paste-back edits. All ten detectors with a paste-back AUC of at least 0.70 sit below the diagonal: worse on whole-frame edits.

Viewers did not close the gap. Twenty-one laypeople without forensic training rated 120 videos and 30 images each on a four-step scale from real to fake. On the whole-frame head swaps that were hardest for detectors, they rated 33% as fake and reached an AUC of 0.67, against 0.99 for paste-back head swaps. They also rated 7 to 13% of real videos as fake.

Adding a pasting edge or a blurred head to fixed whole-frame outputs made detectors catch them more often, so both side effects of pasting act as cues. One whole-frame editor was detected well without either, so the missing seam explains only part of the gap.

Retrained on NoSeam data, one detector, Effort, raised its recall on seven whole-frame editors it had never seen from 35.8% to 67.0%. Training it only on older paste-back fakes, made from the same training identities, lowered that recall to 27.7%.

## Limits and ethics

NoSeam includes no commercial editors, only open-weight ones, so commercial outputs may differ. Its clothing and background tests are small, and their recall is unstable. Heavy video compression lowered every detector: at the strongest setting tested, the two retrained detectors' average recall on whole-frame edits fell from 64.7% to 13.4%.

The videos show real people, taken from public research datasets. The paper says the benchmark will be released for research use only, under a data agreement that forbids redistribution and re-identification and requires deletion on request. The viewer study did not seek ethics board approval, because participants only rated videos and images and no personal information was collected. All participants gave informed consent.

## Why it matters

The authors conclude that detector tests should vary how a fake is made, not only which tool made it. A high score on pasted-in fakes does not show that a detector can judge whether a person in a whole-frame edited video is real.

## Sources

- [arXiv: NoSeam: Exposing a Detection Gap in Whole-Frame Person Editing](https://arxiv.org/abs/2612.22751), 14 December 2026
- [arXiv: NoSeam, full text (HTML version)](https://arxiv.org/html/2612.22751v1), 14 December 2026

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
