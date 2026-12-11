# One model builds a head avatar from a photo at three levels of detail, trading quality for setup time

A preprint reports that a sparser version of its single-photo head avatar took about 131 ms to build instead of about 1565 ms, at a cost in reconstruction scores.

A team at Northeastern University in Shenyang, China, describes a single model that turns one portrait photo into an animatable 3D head avatar at a chosen level of detail. The preprint, titled UniResAvatar, was [posted on Research Square on 27 November 2026](https://doi.org/10.21203/rs.3.rs-11744592/v1).

## What the authors measured

The avatar is built from small 3D blobs called Gaussians, placed on a standard head mesh. The authors trained one shared model at three densities: 1,256, 5,023 and 20,018 Gaussians. In their evaluation on 50 video clips from the VFHQ test set, building the avatar at the sparsest level took 131.122 milliseconds, against 1565.106 milliseconds at the densest level, measured on one NVIDIA L40 graphics card. Peak graphics memory fell from 3713.9 MB to 3117.4 MB.

The denser avatars scored better on all three image comparison measures the authors used (PSNR, SSIM and LPIPS), which compare generated frames with the real video frames. In the authors' own tests, the densest level also beat four earlier public methods on these image measures. It did not lead on identity similarity or expression error, where earlier methods scored better.

## What the numbers do not cover

The timing refers to one-time construction of the base avatar from the photo. It excludes model loading and image preprocessing, and it is not the time needed to animate or render each video frame, which the paper does not report. The quality scores are automatic image metrics. The paper reports no viewer study, so it says nothing about how real or natural the avatars look to people.

The authors list limits themselves: only the three trained levels were tested, and hair, accessories and large head movements may show stretched textures or distorted outlines.

## Sources

- [Research Square: Zhang Z, Zhang W, Lei W, Liu R, Zhang X., UniResAvatar preprint](https://doi.org/10.21203/rs.3.rs-11744592/v1), 2026-11-27
- [Research Square: preprint PDF](https://assets-eu.researchsquare.com/files/rs-11744592/v1_covered.pdf)

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
