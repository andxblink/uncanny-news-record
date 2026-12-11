# Meta's Ava-256 dataset recorded 256 people twice: in a dome and in a headset

Meta Reality Labs Research released avatar data captured both in a high-resolution dome and with a commercial headset, plus code to build and drive avatars.

Making a photorealistic avatar of a person and animating it during a call are two different jobs. Meta Reality Labs Research's Ava-256 dataset is built around that split. According to Meta's [project page](https://www.meta.com/emerging-tech/codec-avatars/ava256/), Ava-256 contains data from 256 subjects, each "collected in both a high-resolution dome" and with a commercially available head-mounted display (HMD).

The page does not give a publication date. It lists 256 dome sessions, 256 head-mounted display sessions and more than 200 million images.

## Two capture settings, two tasks

The two settings are not equal. Meta describes the dome as high-resolution, while the headset is an ordinary commercially available device, the kind someone would actually wear during a call. Ava-256 pairs the two for the same people. In addition to images, Meta [says](https://www.meta.com/emerging-tech/codec-avatars/ava256/) it provides keypoints, segmentations, tracked meshes and other assets needed for "creating and driving high-quality photorealistic avatars." Creating means building the avatar. Driving means animating it from what a headset can observe in real time.

## What Meta released

The page lists code and pre-trained models for avatar creation, along with what Meta calls out-of-the-box avatar driving from an HMD. It also offers a pipeline, assets and benchmarks to evaluate both tasks.

Two models are named. A universal decoder is described as a multi-identity model of personalised, relightable head avatars with a consistent expression latent space. A universal encoder is described as a model that can drive that decoder using images from head-mounted cameras.

Meta frames the release as a toolkit to bootstrap research into end-to-end photorealistic telepresence at scale. The page links to GitHub and still lists the official publication as coming soon. The dataset has since been described in a paper in the NeurIPS 2024 Datasets and Benchmarks Track.

## What the page does not say

The project page describes research assets. It does not announce a consumer product built on them, and it does not give details of how the 256 participants consented. The authors' [datasheet](https://github.com/facebookresearch/ava-256/blob/main/DATASHEET.md) says participants gave informed written consent to both capture and distribution of the data, and that the dataset is released under a CC BY-NC 4.0 licence. The participants' images are not reproduced here.

## Why it matters

Telepresence avatars face a basic gap. The most detailed record of a person comes from a dedicated capture setup like the dome. The live signal during a call comes from whatever the headset can see. A dataset that records the same people in both settings lets researchers study how to bridge that gap. For anyone judging whether an avatar on a call truly reflects the person behind it, the quality of that bridge is one contributor to how faithful each expression is.

## Sources

- [Meta: Ava-256 Dataset](https://www.meta.com/emerging-tech/codec-avatars/ava256/), Meta Reality Labs Research project page, date not stated
- [facebookresearch/ava-256: Datasheet](https://github.com/facebookresearch/ava-256/blob/main/DATASHEET.md), dataset publicly available from 12 June 2024
- [NeurIPS 2024 Datasets and Benchmarks Track: Codec Avatar Studio: Paired Human Captures for Complete, Driveable, and Generalizable Avatars (PDF)](https://proceedings.neurips.cc/paper_files/paper/2024/file/9712b78386cebdc3db7f1a48c2d20edb-Paper-Datasets_and_Benchmarks_Track.pdf), 2024

*Correction, 28 November 2026. An earlier version said only that the project page gives no consent details and repeated its stale publication status. The authors' datasheet documents consent and licence terms, and the dataset has been described in a NeurIPS 2024 paper. It also said the bridge between capture and headset data decides how faithful each expression is; it is one contributor.*

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
