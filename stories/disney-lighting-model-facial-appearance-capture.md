# Why face capture gets skin wrong, and how Disney Research modelled the light better

A Eurographics 2022 paper shows that nearby lights, polarisation and light bouncing across the face skew captured skin maps, and corrects all three.

To render a digital double convincingly, studios first capture how a real person's skin reflects light: its colour, shine and fine surface detail. A 2022 paper from DisneyResearch|Studios and ETH Zurich argues that common shortcuts in that capture step distort the result, and shows how to remove three of them at a small extra cost. [Improved Lighting Models for Facial Appearance Capture](https://studios.disneyresearch.com/2022/04/25/improved-lighting-models-for-facial-appearance-capture/) is by Yingyan Xu, Jérémy Riviere, Gaspard Zoss, Prashanth Chandran, Derek Bradley and Paulo Gotardo. The Eurographics digital library made the paper public on 22 April 2022, according to its [repository record](https://diglib.eg.org/server/api/core/items/d1512f3d-4924-46e6-86dd-71cf6d75d2b0). Disney's project page, dated 25 April 2022, lists it under Eurographics 2022.

## The shortcuts

Appearance capture works by inverse rendering. According to the [paper](https://studios.disneyresearch.com/app/uploads/2022/03/Improved-Lighting-Models-for-Facial-Appearance-Capture.pdf), a computer re-renders a face many times and compares the result with real photos from several cameras until the estimated skin properties match. To keep the computation manageable, methods often make assumptions that "do not hold in reality".

The authors single out three. Lights are treated as very far away, although capture studios often have lights close to the face, so the angle of incoming light varies across it. Only direct light is counted, ignoring light that bounces off other parts of the face. And polarisation filters are assumed to separate the matte and shiny parts of reflection perfectly, which does not hold for every camera angle in a multi-view rig.

The consequence, the authors write, is that the model's free parameters "tend to overshoot to account for the missing indirect lighting". In their examples, the estimated skin colour came out wrong around the eyes and the sides of the nose.

## The fixes

The team started from an existing single-shot capture system with 32 polarised LED bars about one metre from the face and twelve cameras. They reconstructed the actual 3D positions of the LED bars from the usual mirror-sphere calibration images. They modelled polarised light transport explicitly instead of assuming the shiny component vanishes in cross-polarised views. And they added a texture-space method for light bouncing between parts of the face.

The paper reports better reproduction of shadow edges under harsh lighting, fewer artifacts in the recovered specular map, and smaller over- and under-estimates in face concavities. The indirect lighting step raised computation by 15 to 20 percent.

## Limits

Reconstructing the light positions needs human annotation. The gain is not obvious under smooth, even lighting. Some dark regions remained in the specular map, which the authors suggest could need extra camera views from above or more complete lighting.

## Why it matters

A digital face is only as believable as the skin data behind it. Errors baked in at capture, such as misjudged skin colour around the eyes, can carry into later renderings of that person. This paper shows that some of those errors come from the physics shortcuts of the capture rig itself.

## Sources

- [DisneyResearch|Studios: Improved Lighting Models for Facial Appearance Capture](https://studios.disneyresearch.com/2022/04/25/improved-lighting-models-for-facial-appearance-capture/), 25 April 2022
- [Xu et al.: paper (PDF)](https://studios.disneyresearch.com/app/uploads/2022/03/Improved-Lighting-Models-for-Facial-Appearance-Capture.pdf), 2022
- [Eurographics Digital Library: Improved Lighting Models for Facial Appearance Capture](https://diglib.eg.org/server/api/core/items/d1512f3d-4924-46e6-86dd-71cf6d75d2b0), 22 April 2022

*This post was written with AI. Every claim was checked against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
