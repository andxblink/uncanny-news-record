# Selfrionette lets VR users steer a whole avatar by pressing with their fingertips

A UIST 2024 paper, now on arXiv, tested a fingertip force controller for VR avatars against body and finger tracking in two small user studies.

A controller called Selfrionette lets people move a full-body avatar in virtual reality by pressing with their fingertips instead of moving their arms and legs. Its designers, Takeru Hashimoto of the University of Tokyo and Yutaro Hirao of the Nara Institute of Science and Technology, report that it gave touch sensations rated about as realistic as full body tracking, though it felt less like one's own body in a simple reaching task. The paper, [Selfrionette: A Fingertip Force-Input Controller for Continuous Full-Body Avatar Manipulation and Diverse Haptic Interactions](https://arxiv.org/abs/2611.03052v1), was published in the proceedings of the ACM UIST '24 conference, with an online date of 11 October 2024 in its [Crossref record](https://api.crossref.org/works/10.1145/3654777.3676409). The device was shown publicly earlier, at Maker Faire Kyoto on 27 and 28 April 2024, according to a [NAIST exhibition report](https://www.naist.jp/sankan/content/topics/topics2024/topics_report_240430_MFK202424.html). An author-prepared version of the paper was submitted to arXiv on 2 November 2026.

## How it works

According to the [paper](https://arxiv.org/pdf/2611.03052v1), the device holds the fingers in place against load cells that measure five degrees of freedom per hand: three axes for the index finger and one each for the thumb and middle finger. Index-finger force moves the avatar's hands, the thumbs move the legs, and the middle finger closes the hand. Because the fingers are fixed, users feel a counterforce matching what they press. By changing how much force it takes to move, the system can make a grasped object feel heavier or walking underwater feel harder.

The authors frame this as a way to embody an avatar without the space or mobility that full body tracking needs.

## What the studies found

The first study had 18 participants, nine men and nine women, perform reaching tasks under three conditions: Selfrionette, body tracking and finger tracking. Body tracking scored highest on ownership, agency and self-location, the three parts of the embodiment questionnaire. Selfrionette and finger tracking did not differ significantly from each other on those scores. Participants rated finger tracking as more tiring than Selfrionette, and the three conditions differed significantly in usability scores.

The second study, with eight participants, asked people to judge weight, friction and compliance through the avatar's hand. Here the paper reports no significant difference in embodiment between Selfrionette and body tracking. Haptic realism was rated significantly higher for Selfrionette than for finger tracking, and the authors describe its realism as comparable to body tracking. Total workload on the NASA-TLX questionnaire was significantly lower with body tracking than with either alternative.

## Limits

Exposure was brief. In the first study, each condition consisted of ten 30-second reaching trials, about five minutes of reaching in all, alternating with a self-localization task, in a session of about 45 minutes. The authors write that "longer usage duration is needed to instill a sense of embodiment". Some participants still struggled after ten repetitions. One of the authors, after more practice, reached an average reaching time of 1.50 seconds against 1.24 seconds with body tracking. The authors say larger samples are needed.

## Why it matters

How strongly someone feels an avatar is theirs depends on how its movements and touch line up with their own. Selfrionette tests whether that link can survive when the real body barely moves. The early answer from these two small studies is mixed: haptic realism held up, while embodiment in the reaching task stayed below body tracking after about five minutes of reaching per condition.

## Sources

- [Crossref: Selfrionette, UIST '24 record](https://api.crossref.org/works/10.1145/3654777.3676409), 11 October 2024
- [arXiv: Selfrionette, author-prepared version](https://arxiv.org/abs/2611.03052v1), 2 November 2026
- [Hashimoto, Hirao: Selfrionette (PDF)](https://arxiv.org/pdf/2611.03052v1), 2 November 2026
- [NAIST: Maker Faire Kyoto 2024 exhibition report](https://www.naist.jp/sankan/content/topics/topics2024/topics_report_240430_MFK202424.html), 2 May 2024

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
