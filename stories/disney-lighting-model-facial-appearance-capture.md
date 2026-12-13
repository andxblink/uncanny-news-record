# Face scans can get skin wrong when software simplifies the light, a 2022 paper showed

A 2022 paper from DisneyResearch|Studios and ETH Zurich found that simplified lighting models skew face scans, and tested three fixes.

One step in building a convincing digital double of a real person is measuring how their skin handles light: its colour, its shine and the fine bumps of its surface. A 2022 paper from DisneyResearch|Studios and ETH Zurich showed that common shortcuts in this measuring step skew the results, and tested three fixes. [Improved Lighting Models for Facial Appearance Capture](https://doi.org/10.2312/egs.20221019) is by Yingyan Xu, Jérémy Riviere, Gaspard Zoss, Prashanth Chandran, Derek Bradley and Paulo Gotardo. It appeared among the short papers of Eurographics 2022, and the Eurographics digital library lists it as available from 22 April 2022. Disney's [project page](https://studios.disneyresearch.com/2022/04/25/improved-lighting-models-for-facial-appearance-capture/) is dated 25 April 2022.

## How the measuring works

In the method, called appearance capture, a computer guesses the skin's properties, draws the face with that guess, compares the drawing with real photos from several cameras and adjusts, a large number of times, the [paper](https://studios.disneyresearch.com/app/uploads/2022/03/Improved-Lighting-Models-for-Facial-Appearance-Capture.pdf) explains. Because that is slow, methods often build in simplifications that, in the authors' words, "do not hold in reality".

## Three shortcuts

The authors name three. First, the lamps are treated as if they were very far away, so that light from each lamp reaches every part of the face at the same angle. Capture studios often have lamps close to the face, so the angle changes across it.

Second, only light coming straight from the lamps is counted. Light that bounces from one part of the face onto another is ignored. The software's adjustable settings then "tend to overshoot to account for the missing indirect lighting", the authors write. In their examples, the measured skin colour came out wrong around the eyes and the sides of the nose.

Third, polarising filters on the lamps and on some of the cameras are assumed to split the light reflected by the skin cleanly into a matte part and a shiny part. With many cameras at different angles, that split cannot be perfect for every camera, the paper says, and the authors saw it get worse for cameras looking up at the face from below.

## The fixes

The team started from an existing capture system that takes its photos in a single shot: 32 LED light bars, in 16 pairs about one metre from the face, and twelve video cameras in four groups of three. To locate each light bar, they used the usual calibration photos of a mirror ball from several cameras. A person marks the corners of each bar's reflection by hand, and the software calculates where the bar sits. The image above shows one such photo, with the light positions the method calculated drawn in purple.

They also modelled how the filtered light really reflects off skin, and added a way to count light bouncing between nearby parts of the face.

## What changed

Compared with the original system, the paper reports that shadow edges under harsh lighting were reproduced more closely, the map of the skin's shine showed fewer flaws, and the colour errors around the eyes and nose were largely reduced. Counting the bounced light raised the computing cost by 15 to 20 percent.

## Limits

Placing the lights needs a person to mark the photos by hand, and the benefit of the more exact light positions is not obvious under soft, even lighting. Some dark patches remained in the map of the skin's shine, which the authors suggest could need extra camera views, for example from above, or lighting from more directions.

A digital double can only look as real as the skin measurements behind it. This paper showed that some errors in those measurements came not from the face itself, but from how the software modelled the light.

## Sources

- [Eurographics Digital Library: Improved Lighting Models for Facial Appearance Capture](https://doi.org/10.2312/egs.20221019), 22 April 2022
- [DisneyResearch|Studios: Improved Lighting Models for Facial Appearance Capture](https://studios.disneyresearch.com/2022/04/25/improved-lighting-models-for-facial-appearance-capture/), 25 April 2022
- [Xu et al.: Improved Lighting Models for Facial Appearance Capture (PDF)](https://studios.disneyresearch.com/app/uploads/2022/03/Improved-Lighting-Models-for-Facial-Appearance-Capture.pdf), 2022

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
