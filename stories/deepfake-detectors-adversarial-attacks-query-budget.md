# Tiny pixel changes fooled 15 deepfake video detectors, and no tested defence held

A study attacked 15 research detectors of face-swap videos. Small, planned pixel changes fooled them all, and none of nine defences held up.

Software that is meant to spot face-swapped videos can be steered into the wrong answer by small, deliberate changes to the pixels, and the nine protective measures researchers tried did not stop it. That is the finding of a [paper](https://arxiv.org/pdf/2612.09263v1) posted to the [arXiv](https://arxiv.org/abs/2612.09263) research archive on 6 December 2026 by Shaikh Akib Shahriyar and four co-authors from the Rochester Institute of Technology, the Naval Postgraduate School and Washington University in St. Louis.

## Detectors and attacks

A deepfake detector is a program that looks at a video of a face and estimates whether it is genuine or manipulated. The team trained 15 such detectors, grouped into four families: general image networks, detectors that look for spatial clues such as blending marks, detectors that look for traces in an image's fine-grain patterns (its frequencies), and detectors that judge a run of frames together. They tested them on FaceForensics++, an established collection of manipulated videos, and on a version of DF40 that keeps its 23 face-swap and face-reenactment methods. Face reenactment makes a real person's face copy someone else's expressions or speech. One of the 23 is HeyGen, a commercial avatar service.

An adversarial attack adds changes too small to notice that are calculated to flip the detector's verdict. In the main tests, each pixel could change by at most 8 of 255 brightness steps. The paper measures how much contact with the detector an attacker needs, counted in queries: each query sends one video and reads the answer.

## What the attacks achieved

The cheapest attack is zero-query transfer. The attacker builds the altered video against a detector of their own, then submits it once to the real target, so rate limits and query monitoring never come into play. On FaceForensics++, one transfer method reached at least 39 percent success between every pair of detector families. On DF40, transfer between frequency detectors reached a median of 90.0 percent. Success here means flipping a verdict the detector had got right. The authors conclude that "opacity and rate limits alone cannot protect closed APIs," meaning detectors offered only as a hidden online service.

With up to 1,000 queries that return a confidence score, frequency detectors broke first. On DF40 their median success reached 75 percent, against 27 percent for video detectors. With up to 25,000 queries that return only "real" or "fake", every image-based family reached 97 to 99 percent success. Three video detectors held to between 66.4 and 71.4 percent on FaceForensics++. Within 25,000 queries, attackers never got to 95 percent of what an attacker with full access to the detector achieves. The authors put that delay at more than 3.6 times the queries the simplest detectors needed, and more than 4.4 times on DF40.

## Why it matters

Detectors are used, the authors note, in content moderation, identity checks and checks of where media came from. The people at stake include "users affected by automated authenticity decisions". The nine defences included retraining on attacked examples, extra decision regions and filters that clean an image before checking. Some bought time on video detectors. But in all 16 pairings of detector and defence tested on DF40, the detector ranked real and fake videos worse than a coin toss within 1,500 queries, and attacks designed around the defence reached 66.4 to 94.1 percent success there. The authors advise buyers to test detectors this way, to return only a yes or no answer and to watch for unusual query patterns.

## What the paper does not show

The tests used research models, not commercial detection services. DF40's categories for entirely synthetic faces and face editing, which hold its diffusion-made images, were left out, so fakes from those newer generators were not tested. HeyGen and DeepFaceLab had only 8 and 15 test fakes. Some adaptive tests were limited by computing cost. Combining different detector types is, in the authors' words, "an untested hypothesis". The paper is a preprint, and the authors withhold their attack code.

## Sources

- [arXiv: SoK: The Practical Robustness Frontier: Cost-Aware Vulnerability Analysis for Deepfake Detectors](https://arxiv.org/abs/2612.09263), 6 December 2026
- [Shahriyar et al.: SoK: The Practical Robustness Frontier (PDF)](https://arxiv.org/pdf/2612.09263v1), 6 December 2026

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
