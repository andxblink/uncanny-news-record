# Why actors were asked to shave for face capture, and a 2022 method that tracked the beard

A 2022 Disney Research and ETH Zurich method reconstructs facial hair and the skin beneath it through a performance, so actors need not shave.

Digital doubles of actors are often built from multi-camera face capture, and that capture has come with a common request: shave first. Beards, moustaches and even eyebrows confuse the reconstruction. In 2022, researchers at Disney Research and ETH Zurich presented what they described as the first method to reconstruct and track dense 3D facial hair, along with the skin underneath, through an entire facial performance. The paper, [Facial Hair Tracking for High Fidelity Performance Capture](https://studios.disneyresearch.com/2022/07/24/facial-hair-tracking-for-high-fidelity-performance-capture/), is by Sebastian Winberg, Gaspard Zoss, Prashanth Chandran, Paulo Gotardo and Derek Bradley. It appeared in ACM Transactions on Graphics, volume 41, number 4, for SIGGRAPH 2022, and its [Crossref record](https://api.crossref.org/works/10.1145/3528223.3530116) gives an online publication date of 22 July 2022.

## Why facial hair was a problem

According to the [paper](https://studios.disneyresearch.com/app/uploads/2022/07/Facial-Hair-Tracking-for-High-Fidelity-Performance-Capture.pdf), capture systems built for smooth skin turn many thin, overlapping hairs into what the authors call largely incorrect, shrink-wrapped surfaces. So actors were consistently asked to shave before capture.

The authors list the costs. If the digital character is meant to have the actor's beard, artists must add it back by hand on top of the shaved skin. Many actors are unwilling to shave because it changes their appearance, and regrowth can take months, which constrains when principal photography and face capture can be scheduled. Earlier facial hair methods, they write, handled only static faces and did not track hair over time.

## How it works

The method uses a standard face capture rig: 14 synchronised colour cameras under uniform lighting, without the dense arrays of 70 or more cameras that some hair capture methods need. Each actor first performs a small head rotation with a neutral expression. Sparse hair reconstructions from many frames are registered together into one dense reference hairstyle for that person.

That hairstyle is then tracked through the actual performance, dialogue or a range of expressions, and the tracked hair is used to guide the estimate of the skin surface beneath it. The result is hair and face geometry with consistent structure over time, which the authors say fits production animation pipelines and can be edited. In one example the beard was digitally trimmed across a whole captured sequence.

## What the paper shows

The team captured five actors with differing facial hair length, density and colour, from sparse and short to dense full beards. The results are qualitative, shown as overlays on the input images, and the authors say they were generated automatically without artist cleanup. They acknowledge that not every hair aligns perfectly with the images.

They also list open problems. Extremely long facial hair was not tested. Hair whose colour is too close to the skin is a challenge. The recovered hairs are not rooted in the face surface, and skin texture maps under the hair were not yet recovered.

## Why it matters

The method serves two kinds of digital double. One keeps the actor's real facial hair for a more faithful digital actor. The other discards the hair and keeps the estimated skin, producing a clean-shaven double, in the authors' words, without requiring the actor to shave. For the five actors tested on this rig, the facial hair could stay in place during capture.

## Sources

- [Disney Research Studios: Facial Hair Tracking for High Fidelity Performance Capture](https://studios.disneyresearch.com/2022/07/24/facial-hair-tracking-for-high-fidelity-performance-capture/), 24 July 2022
- [Winberg, Zoss, Chandran, Gotardo, Bradley: Facial Hair Tracking for High Fidelity Performance Capture (PDF)](https://studios.disneyresearch.com/app/uploads/2022/07/Facial-Hair-Tracking-for-High-Fidelity-Performance-Capture.pdf), ACM Transactions on Graphics 41(4), July 2022
- [Crossref: record for doi:10.1145/3528223.3530116](https://api.crossref.org/works/10.1145/3528223.3530116), published online 22 July 2022

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
