# Calibration with synthetic faces faltered on overhead camera footage

In a test of forensic face comparisons, a method for weighing the evidence worked well on head-on photos but gave too little weight to some genuine matches.

Zeno Geradts used AI-generated faces to work out how much weight to give a face recognition score. In a [revised preprint](https://arxiv.org/pdf/2611.37694v2), he reports that the method worked well on photographs taken head-on but fared poorly on overhead surveillance footage.

One test used [ForenFace](https://arxiv.org/pdf/2611.37694v2), a collection of images of 97 people from six surveillance cameras. Across the whole collection, Geradts looked at pairs of pictures known to show the same person. When he used synthetic faces to interpret the scores, the evidence pointed to two different people in 23% of those pairs. When he used real examples from ForenFace, that share was 7%.

## What a score can tell you

A face recognition system gives two images a [score for how similar the faces look](https://pure.uva.nl/ws/files/116330857/1_s2.0_S037907382200069X_main.pdf). To interpret it, a researcher can look at scores for pairs whose identities are known. How likely is a score like this if the pictures show the same person? How likely is it if they show different people?

Dividing the first likelihood by the second gives a [likelihood ratio](https://pure.uva.nl/ws/files/116330857/1_s2.0_S037907382200069X_main.pdf). Learning how to turn a score into that ratio is called calibration. A ratio of one gives neither explanation an advantage. Below one, the evidence favours different people.

The [23% and 7%](https://arxiv.org/pdf/2611.37694v2) measure how often the ratio fell below one. Neither figure tells us how often someone was wrongly identified.

## A new test for the synthetic faces

In his [November preprint](https://arxiv.org/pdf/2611.37694v1), Geradts reported promising results on a surveillance collection called SCface. He had selected the method on SCface itself, so the results needed confirmation elsewhere. His [31 December revision](https://arxiv.org/abs/2611.37694v2) added ForenFace, another surveillance collection called ChokePoint and a set of frontal studio portraits called [colorFERET](https://arxiv.org/pdf/2611.37694v2).

Geradts [generated portraits from text descriptions](https://arxiv.org/pdf/2611.37694v2) and made versions that resembled surveillance stills. To put each score in context, he compared the face under examination with the same 600 synthetic faces. He used those scores to adjust the original score before applying the calibration he learned from synthetic stills. When calibrating on real images, he kept the people used for calibration separate from those used to test it.

Geradts also used [a measure called Cllr](https://pure.uva.nl/ws/files/116330857/1_s2.0_S037907382200069X_main.pdf) that takes account of both the direction and the strength of the evidence. A ratio that strongly favours the wrong explanation carries a bigger penalty than one that barely favours it. Lower is better.

On the [colorFERET portraits](https://arxiv.org/pdf/2611.37694v2), both calibrations scored 0.001. Within ForenFace, the synthetic calibration also scored 0.001 on images from the camera facing people head-on. On images from two overhead cameras it scored 1.45 and 1.09.

Geradts [attributes the gap](https://arxiv.org/pdf/2611.37694v2) to how well the generated images covered the conditions the cameras captured. He tested the forensic surveillance footage with just one commercial system. The paper withholds its maker and version.

## Sources

- [arXiv: Synthetic faces for demographic bias testing and likelihood-ratio calibration in forensic face comparison, revision history](https://arxiv.org/abs/2611.37694v2), 31 December 2026
- [arXiv: Synthetic faces for demographic bias testing and likelihood-ratio calibration in forensic face comparison, revised preprint](https://arxiv.org/pdf/2611.37694v2), 31 December 2026
- [arXiv: Demographic bias and likelihood-ratio calibration in forensic face comparison, measured with synthetic faces and checked against real ones](https://arxiv.org/pdf/2611.37694v1), 27 November 2026
- [Forensic Science International: Calibration of score based likelihood ratio estimation in automated forensic facial image comparison](https://pure.uva.nl/ws/files/116330857/1_s2.0_S037907382200069X_main.pdf), 7 March 2022

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
