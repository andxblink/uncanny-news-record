# emg2face animates a detailed 3D face from facial muscle signals instead of video

UBC and Google researchers drove a high-resolution face model from 64 skin electrodes in 25 people, with a median vertex error of 0.43 mm.

Researchers from the University of British Columbia and Google report that electrical signals from facial muscles, picked up by fabric electrode grids on the skin, can drive a detailed 3D face model without any camera looking at the face. The preprint, [emg2face: Expressive Facial Animation with High-Density Surface EMG](https://arxiv.org/abs/2610.09304v1), was submitted to arXiv on 7 October 2026 by Ganidhu Abey, Wendy Greening, Ashika Kamboj, Leonhard Helminger, Abhijeet Ghosh, Karel Petranek, Sergio Orts Escolano and Dinesh K. Pai. It appeared among new submissions in arXiv's [Graphics listing](https://arxiv.org/catchup/cs.GR/2026-10-08) on 8 October. It is an arXiv preprint with no journal reference.

## The problem

Avatars in virtual reality need the wearer's expressions, but the headset covers the upper face. According to the [paper](https://arxiv.org/pdf/2610.09304v1), cameras inside or on headsets see only oblique and incomplete views, and cameras pointed at the face raise privacy concerns. Video also sees only the result of muscle activity, not the activity itself.

The team used two textile grids with 32 electrodes each, one on the forehead, where a headset would sit, and one on the side of the face. The 64 channels were recorded at 2,048 Hz while a camera filmed the face. A staged fit matched the GNM head model, with 383 expression blendshapes, to 478 MediaPipe landmarks tracked from that video. A neural network then learned to predict all 383 expression weights from muscle signals alone, 100 times per second. The authors also built a synchronisation method using audio tones recorded by both devices, which they report aligns the two within 0.2 milliseconds.

## What the paper reports

Twenty-five participants, aged 19 to 70, performed eight cued expressions, mostly of the upper face, such as brow raises and blinks, plus smiling and counting from one to five. On held-out repetitions, the median correlation between predicted and video-fitted expression weights was 0.76, ranging from 0.48 to 0.92 across people. Predictions explained a median 64 percent of the variance in facial motion. The median vertex error was 0.43 mm, about half the 0.87 mm error of a face that simply held each person's average expression. The eye region, which a headset hides, was predicted as well as the rest of the face. The 25-person evaluation used uncovered faces: the paper shows a headset only as an illustration and tested occlusion with a sleep mask on one person.

With the forehead grid alone, the median correlation dropped to 0.72 and explained variance to 57 percent. Seven participants with signs of poor electrode contact scored lower and missed most blinks. The paper also shows expressions transferred to other human faces and to non-human characters, including a squirrel.

## Limits

The authors list several. Processing is not causal, so a prediction arrives about 1.3 seconds after the movement, which they say is too slow for real-time animation. The setup used bulky lab amplifiers. Each network is trained for one person from a session with synchronised video, and it does not yet generalise to free conversation. The ground truth came from a single camera and MediaPipe, which they describe as "a major limitation" because it captures depth poorly and has few forehead landmarks.

## Why it matters

The paper opens by noting that facial movements carry information "critical for human social communication". A route from muscle activity to expression, independent of cameras, points to headset avatars that show the expressions their wearers actually make, including around the eyes. The work remains a per-person lab result for now.

## Sources

- [arXiv: emg2face: Expressive Facial Animation with High-Density Surface EMG](https://arxiv.org/abs/2610.09304v1), submitted 7 October 2026
- [Abey et al.: emg2face (PDF)](https://arxiv.org/pdf/2610.09304v1), submitted 7 October 2026
- [arXiv: Graphics, new submissions](https://arxiv.org/catchup/cs.GR/2026-10-08), 8 October 2026

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
