# EEG decoder separates real and AI faces only slightly above chance in new viewers

A reanalysis of brain recordings from 26 students found a weak but reliable signal for photo versus AI face. The viewers were never asked which was which.

A computer program that reads brain recordings could tell whether a person had just seen a real photograph or an AI-generated face only slightly better than a coin flip, but the result held up statistically, for people whose recordings it had never been trained on. That is the finding of a [study published on 18 December 2026 in Applied Sciences](https://www.mdpi.com/2076-3417/16/24/12566) by Elia Mengozzi of the University of Milan and Alice Mado Proverbio of the University of Milano-Bicocca.

The program is not the viewers. The 26 young adults in the study were never asked whether a face was real or generated. Their task was to press a key whenever a face appeared with a blue tint. The result says something about patterns in their brain signals, not about whether they could consciously spot the AI faces.

## What the study did

The team analysed 9878 single responses recorded by electroencephalography (EEG), which measures the brain's electrical activity through electrodes on the scalp. Participants watched 220 real photographs from the Flickr-Faces-HQ collection and 220 portraits made with StyleGAN2, an image generator, each shown for 800 milliseconds. The faces were of young White adults, chosen to roughly match the participants' age range.

A linear classifier, a fairly simple statistical model, read signals from 32 electrodes. To test it fairly, the researchers trained it on some participants and presentation sequences and tested it on others it had not seen. On that test, its area under the curve (AUC), a score where 0.5 means guessing and 1.0 means perfect, was 0.5607, with a 95 percent interval of 0.5384 to 0.5821. Its balanced accuracy, which weighs real and generated faces equally, was 53.96 percent, against 50 percent for guessing. The signal was strongest 160 to 200 milliseconds after a face appeared, with a second, smaller peak at 280 to 320 milliseconds.

## Not a new recording

The data come from the same experiment behind a [Scientific Reports paper of 30 June 2026](https://www.nature.com/articles/s41598-026-59487-7) by Proverbio and Mariia Dosaikina, which recorded 30 participants and reported differences in averaged brain responses. The new paper analysed the 26 kept in that study after four exclusions for recording artefacts or too few usable trials. What is new is whether single responses carry enough information to sort faces across different people. [The authors note](https://www.mdpi.com/2076-3417/16/24/12566) that an earlier study by Moshel and colleagues had decoded real and generated faces from EEG within the same observers.

In a separate check reported in the earlier paper, 25 other students sorted the same faces as artificial or real. They called only 33 percent of the AI faces artificial, while they identified 62 percent of the real faces correctly. That check used a separate group, so the new study cannot link the brain signal to anyone's own judgement. The authors say so.

## Limits

The authors call external generalisability the main limitation: one recording session, 26 young adults, one task, one photo source and one generator. The AI faces had been rated as more attractive and familiar than the photographs, so the classifier may partly pick up those impressions rather than artificial origin as such.

The order in which faces were shown also carried clues. A model given only each face's place in the viewing order, within its sequence and across the whole session, reached an AUC of 0.5449. The brain signal still separated the faces after the researchers adjusted for order, eye movements and the two preceding images, but the gain from adding EEG to the expanded order model was uncertain. Average scores for individual participants ranged from 0.4695 to 0.6397, and 24 of 26 were above chance. The authors write that the modest accuracy limits decisions about individual trials.

## Sources

- [Applied Sciences: Beyond Visual Realism: Testing the Neural Separability of Real and AI-Generated Faces with Single-Trial EEG](https://www.mdpi.com/2076-3417/16/24/12566), 18 December 2026
- [Scientific Reports: Neural signatures of hyper-realistic AI-generated faces: dissociating behavioral indistinguishability from implicit neural evaluation](https://www.nature.com/articles/s41598-026-59487-7), 30 June 2026

*This post was written with AI. Every claim was checked against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
