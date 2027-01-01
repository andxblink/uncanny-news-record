# TrajSync-RC struggled to spot altered video when the sound was genuine

In a test on the ArEnAV preview, even the version that checked mouth movements ranked visual edits close to chance when the audio was genuine.

The deepfake detector TrajSync-RC struggled to tell genuine recordings of people speaking from clips in which someone had altered the lip movements but kept the original sound. Even the version that examined the pictures performed close to chance. It did considerably better when the pictures were genuine and the voice was synthetic, according to the researchers’ [test results (ZIP)](https://zenodo.org/records/25860613/files/22_Zenodo_Ready_Archive.zip).

The researchers released [TrajSync-RC version 3.2 as a software package](https://zenodo.org/records/25860613) on 1 January. They call their main detector Audio-Scan. It listens for signs of editing in the sound alone. They also built a diagnostic version called Full to see what the pictures could add. It samples five frames a second and [checks, among other things, how closely movement around the mouth follows changes in the sound](https://zenodo.org/records/25860613/files/22_Zenodo_Ready_Archive.zip).

## What the scores mean

Imagine picking one altered clip and one genuine clip at random. Which gets the higher score for signs of tampering? [A measure called AUC](https://developers.google.com/machine-learning/crash-course/classification/roc-and-auc), short for area under the curve, describes how often the detector ranks the altered clip higher. A random ranking scores 0.5. A perfect ranking scores 1. Counting how many clips the detector labels correctly would also require a cutoff for calling a clip fake.

For Full, the researchers [report a mean AUC of 0.4911](https://zenodo.org/records/25860613/files/22_Zenodo_Ready_Archive.zip) across five runs when only the video changed. When only the audio changed, the mean was 0.7387. Both comparisons used the same set of genuine clips.

For a [second table in the archive](https://zenodo.org/records/25860613/files/22_Zenodo_Ready_Archive.zip), the researchers first averaged each clip’s scores over the five runs and then ranked the clips. For video edits with genuine sound, Full scored 0.5056. Its 95% confidence interval, an estimate of uncertainty from resampling the speakers, ran from 0.4499 to 0.5791. That range includes chance. Audio-Scan alone scored 0.5044 by the same method.

## How much video went into the test?

The [researchers used 400 entries from the open preview](https://zenodo.org/records/25860613/files/22_Zenodo_Ready_Archive.zip) of a collection called ArEnAV. In each run they drew 34 of the 40 speaker IDs in the training and validation groups to train the detector. They used the other six to set rules for when it could decline to give a verdict. The test set stayed the same across all five runs and covered 20 other speaker IDs.

Of the [120 test entries](https://zenodo.org/records/25860613/files/22_Zenodo_Ready_Archive.zip), 30 were genuine. The other three groups of 30 had changes to the picture, the sound or both. Two genuine entries share the same file fingerprint, so the list contains only 29 distinct fingerprints for the genuine clips.

The results leave open how well the detector would do on the full collection or on a video sent in for verification. The [Zenodo release](https://zenodo.org/records/25860613) supplies numerical measurements and results but omits the original recordings. The listing gives no indication that the manuscript has passed peer review.

## Sources

- [Zenodo: TrajSync-RC (V3.2) software and reproducibility package](https://zenodo.org/records/25860613), 1 January 2027
- [Zenodo: TrajSync-RC results tables, experiment code and clip lists (ZIP)](https://zenodo.org/records/25860613/files/22_Zenodo_Ready_Archive.zip), 1 January 2027
- [Google for Developers: Classification: ROC and AUC](https://developers.google.com/machine-learning/crash-course/classification/roc-and-auc), updated 11 May 2026

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
