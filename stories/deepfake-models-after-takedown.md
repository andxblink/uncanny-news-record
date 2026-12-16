# Most deepfake models removed in a 2025 takedown are still listed online, study finds

Oxford researchers traced 34,439 deepfake models a site hosted before its 2025 takedown: identical copies of 83.5% were still listed on other hosts.

Removing deepfake models from one website did not remove them from the internet, a new audit by researchers at the University of Oxford finds. In [The Deepfake Hydra](https://arxiv.org/abs/2612.23104), posted on 14 December 2026, Will Hawkins, Chris Russell and Brent Mittelstadt followed 34,439 models that the model-sharing site Civitai hosted before it took down such models in May 2025. The site no longer hosts 99.3% of them. But 98.9% were still listed somewhere online, and an identical copy of 83.5% was listed on at least one other host.

A deepfake model here is a small add-on file that teaches an image generator to produce pictures of one specific, real person. The authors write that the models were designed to generate images of identifiable people, "mostly women". Because such files run on a user's own computer, they can bypass the safety filters of online image services. The authors write that many of the models were used or intended for intimate images made without consent.

## What the audit found

The researchers did not download any model or view any image these models produced, the paper's ethics statement says. They worked from file fingerprints, called hashes: a short code computed from a file's exact bytes, so two files with the same hash are identical. An independent archive that tracks model files by hash led them to 50,767 copies of the models on other hosts. For 61.1% of the models they found a single copy, while two models each had more than 100.

On the one large hub where every copy could be checked, live copies of 6,429 models remained in October 2026, 18.7% of the total. Copies shared privately are invisible to this method, so the authors call their counts lower bounds.

The study also measured how the hub Hugging Face acted. On a single day, 4 August 2025, 4,440 copies across 34 storage folders, called repositories, were recorded as removed, shortly after a news report on such models there. For models with at least one copy removed, 82.8% then had no live copy left on the hub. Since that sweep, 2,395 further copies were uploaded and 134 more were flagged as removed. The authors found models hard to find by name: in a sample of 579, a search turned up a repository holding the model in the first 100 results for 4%. They argue this puts the burden on the people depicted, who would have to find and report every copy themselves.

## What the authors propose

The paper's main remedy is a shared, cross-platform list of the hashes of known deepfake models, checked whenever a file is uploaded and in regular sweeps of existing files. It compares this with hash-sharing systems already used against child sexual abuse material, terrorist content and intimate images shared without consent. The authors note that changing a single byte defeats an exact hash, so they call such a list "a floor for action" rather than a complete solution. They say the list should be run by an independent body with published criteria, appeals, a route for people to submit models of themselves and regular transparency reports, and that it should not be public.

Platforms need not wait for new laws, the authors say. Hugging Face's [content policy](https://huggingface.co/content-policy) restricts "Sexual Content used for harassment, bullying, or created without explicit consent", but, the authors note, it does not expressly address models built to reproduce a real person's likeness. On the law, they point to the United Kingdom's offence of making or supplying a [generator of purported intimate images](https://www.legislation.gov.uk/ukpga/2026/20/section/99), which covers programs and electronic information, in force since June 2026 according to the paper.

The study covers only models tagged as celebrity models on one site in January 2025, so the authors expect the real number of deepfake models to be far higher.

## Sources

- [arXiv: Hawkins, Russell and Mittelstadt, The Deepfake Hydra: An empirical audit of open-weights deepfake models post-takedown](https://arxiv.org/abs/2612.23104), 14 December 2026
- [Hugging Face: Content Policy](https://huggingface.co/content-policy), effective 10 April 2025
- [legislation.gov.uk: Crime and Policing Act 2026, section 99, Purported intimate image generators](https://www.legislation.gov.uk/ukpga/2026/20/section/99), 2026

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
