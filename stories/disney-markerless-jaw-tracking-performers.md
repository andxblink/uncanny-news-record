# How Disney Research tracked an actor's hidden jaw from the skin alone

A 2019 Disney Research method predicts jaw motion from facial skin during performance capture, without markers on the actor's teeth.

A digital face that moves like a real one needs a jaw that moves like a real one, yet in performance capture the jaw is mostly hidden under skin. In 2019, researchers at Disney Research and ETH Zurich presented a method that estimates the jaw's position from the visible skin surface alone, without markers or other additions to the actor. The paper, [Accurate Markerless Jaw Tracking for Facial Performance Capture](https://studios.disneyresearch.com/2019/07/12/accurate-markerless-jaw-tracking-for-facial-performance-capture/), is by Gaspard Zoss, Thabo Beeler, Markus Gross and Derek Bradley. Disney Research lists it under 12 July 2019 and ACM SIGGRAPH 2019, and the [paper itself](https://studios.disneyresearch.com/wp-content/uploads/2019/06/Accurate-Markerless-Jaw-Tracking-for-Facial-Performance-Capture.pdf) carries the reference ACM Transactions on Graphics, volume 38, number 4, July 2019.

## Why the jaw is a problem

In performance capture, an actor is recorded and their facial surface is reconstructed to produce a digital performance that matches the real one. That performance is often transferred to a fantasy creature. According to the authors, knowing the jaw motion behind the captured face is essential at that step and for physical simulation.

Accurate jaw tracking already existed in dentistry and speech analysis, but with invasive tools such as electromagnetic sensors in the mouth or markers fixed to the teeth. In film and games, the authors write, jaw tracking was a very manual step. Artists used the teeth where they were visible and otherwise had to estimate the jaw pose from the surface they could see, a process the authors describe as labour intensive and prone to human error.

## The method

The difficulty is that skin does not follow bone exactly. Skin slides over the jaw as it moves, and it can deform without the jaw moving at all. The researchers' observation was that looking at many skin points at once makes the relationship learnable.

To build training data, they glued markers to the teeth of five subjects and captured them through a large range of jaw motion, recording the facial surface and the true jaw pose at the same time. A set of 242 points on the skin over the chin area serve as input, and five points on the jaw bone serve as output. Support vector regression maps skin movement to jaw movement, and the jaw pose is then fitted to the predicted points.

The approach becomes practical through retargeting. A new actor needs no markers. Instead, a small calibration set is captured, typically five poses: mouth wide open, jaw to the left, to the right, forward and backward. The jaw position in those poses is found by manually labelling a few points on the visible teeth, and the learned mapping is adapted to the new face.

## What the paper reports

On one subject, the predictor was trained on 2,000 frames and tested on the remaining 1,539. The authors report an error consistently below 1 mm, against a common artist baseline, which treats the skin's overall movement as the jaw's, that can exceed 10 mm. In leave-one-out tests across four subjects, and on a fifth never used in training, they report that the method outperformed that baseline in every case.

The authors note a limit. Like most learning-based methods, results depend on how complete the training data is, and they do not expect good predictions for expressions far outside it.

For audiences, the work sits behind the screen rather than on it. When a captured performance is moved onto a digital character, the paper argues, accurate jaw motion is required, and automating it could replace a step the authors describe as largely manual and time-consuming.

## Sources

- [Disney Research Studios: Accurate Markerless Jaw Tracking for Facial Performance Capture](https://studios.disneyresearch.com/2019/07/12/accurate-markerless-jaw-tracking-for-facial-performance-capture/), 12 July 2019
- [Zoss, Beeler, Gross, Bradley: Accurate Markerless Jaw Tracking for Facial Performance Capture (PDF)](https://studios.disneyresearch.com/wp-content/uploads/2019/06/Accurate-Markerless-Jaw-Tracking-for-Facial-Performance-Capture.pdf), ACM Transactions on Graphics 38(4), July 2019

*Correction, 10 December 2026. An earlier version gave an image description that did not match the image.*

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
