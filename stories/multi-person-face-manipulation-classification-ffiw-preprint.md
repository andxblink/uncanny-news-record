# Preprint reports 96.18% for a deepfake detector on a multi-person benchmark

A Research Square preprint reports 96.18% accuracy on 1,987 held-out evaluation instances from a multi-person benchmark, without establishing what one instance is or which data split it came from.

A detection model built to sort videos from a multi-person benchmark into genuine and manipulated ones got 1,911 of 1,987 held-out evaluation instances right, according to a preprint by Sameena Javaid and five co-authors. That is an accuracy of 96.18%. The paper does not establish what one instance is (a video, clip, sequence or frame) or whether the instances came from the validation or the test partition, and the authors report that separation of the partitions by identity or sequence was not verified. Version 1 was [posted on Research Square on 26 November 2026](https://www.researchsquare.com/article/rs-11508304/v1). It is a preprint: the posting itself has not been through peer review, and the platform lists the manuscript as under review at a journal.

## What the model judges

The task, as the authors designed it, is a verdict on the whole clip. The system looks at complete frames and answers one question per video: was anything in it manipulated? It does not locate faces, and it does not say which person in a group shot was altered. That matters for the setting the authors chose. In the part of the FFIW-10K benchmark they used, some faces can be fake while others in the same scene stay genuine, a case the authors say few combined frame-and-sequence detectors have been tested on ([Javaid et al., Research Square](https://doi.org/10.21203/rs.3.rs-11508304/v1)).

The design pairs a compact image network, EfficientNet-B0, that reads detail in each frame with a bidirectional LSTM and a small Transformer layer that weigh how those frames change across a 45-frame sequence. The authors report that training fit on one consumer graphics card with 12 GB of memory ([Research Square](https://www.researchsquare.com/article/rs-11508304/v1)).

## The numbers

The evaluation held 998 real and 989 manipulated instances; the authors do not call it a test set. The model wrongly flagged 38 real instances as fake and missed 38 manipulated ones, 76 errors in total. Our recalculation from those counts gives 1,911 correct verdicts and 96.18%, matching the reported figure. By the same counts, 960 real and 951 manipulated instances were classified correctly ([Javaid et al.](https://doi.org/10.21203/rs.3.rs-11508304/v1)).

## What the result does not show

The authors set narrow limits on their own claim. They report a single training configuration on one benchmark subset. There is no test on a second dataset, no rerun of competing detectors under matched conditions, no repeated training runs with different random seeds and no measured processing time per video. Without ablation tests, the share each module contributes to the score is unknown, and the authors say the findings hold only for the setting they evaluated. Because the partitions were not checked for shared identities or sequences, overlap between training and evaluation data is possible ([Research Square](https://www.researchsquare.com/article/rs-11508304/v1)).

A benchmark score of this kind is a technical measurement on a fixed set of evaluation instances. It says nothing about how well people spot manipulated faces, how the model would perform on video circulating outside the benchmark, or whether it could single out the altered person in a group shot.

## Sources

- [Research Square: Javaid, Zafar, Sajid, Rizvi, Alam and Mohd Su'ud, preprint on a combined spatial and temporal detector evaluated on multi-person FFIW-10K video, version 1](https://www.researchsquare.com/article/rs-11508304/v1), 26 November 2026
- [DOI record for the same preprint](https://doi.org/10.21203/rs.3.rs-11508304/v1), 26 November 2026

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
