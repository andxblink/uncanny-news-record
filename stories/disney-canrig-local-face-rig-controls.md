# CANRig lets animators move one part of a digital face without disturbing the rest

A Disney Research and ETH Zurich face rig learned from animation and capture data lets artists choose, edit by edit, how much of a face a control affects.

When an artist adjusts the lips of a digital character, the eyebrows should stay where they are. A face rig learned from data often cannot promise that. CANRig, a method from Disney Research and ETH Zurich, is designed to keep the natural movement of such learned rigs while letting the artist decide, for each edit, how large an area a control should move. Disney Research lists the paper, [CANRIG: Cross-Attention Neural Face Rigging with Variable Local Control](https://studios.disneyresearch.com/2026/04/04/canrig-cross-attention-neural-face-rigging-with-variable-local-control/), under 4 April 2026 and Eurographics 2026. Its authors are Arad Mohammadi, Sebastian Weiss, Jakob Buhmann, Loic Ciccone, Robert W. Sumner, Derek Bradley and Martin Guay. The [paper](https://studios.disneyresearch.com/app/uploads/2026/03/CANRIG-Cross-Attention-Neural-Face-Rigging-with-Variable-Local-Control-Paper.pdf) appears in Computer Graphics Forum, volume 45, number 2, and the journal's record under [doi:10.1111/cgf.70426](https://doi.org/10.1111/cgf.70426) gives 30 April 2026 as its online publication date.

## The problem

A rig is the set of controls an animator uses to pose a face. According to the [paper](https://studios.disneyresearch.com/app/uploads/2026/03/CANRIG-Cross-Attention-Neural-Face-Rigging-with-Variable-Local-Control-Paper.pdf), traditional rigging takes weeks of expert time, and animators then spend many hours working hundreds of controls. The authors write that many face rigs used in production are still largely based on blendshapes, a library of sculpted expressions mixed together. Neural rigs, which learn how a face moves from recorded or animated examples, automate much of this, but in the authors' account they either give up local control or need face regions marked out by hand in advance.

## How it works

In CANRig the artist places control points, called handles, on the face and sets the region each edit may affect. The model works out how strongly each handle should pull on each point of the face mesh, the grid of points that forms a 3D face, and only inside the chosen region, so one tool can move from a precise local nudge to a broad change. A shape-preserving mode lets artists stack edits in layers without undoing earlier work.

Each character gets its own model, trained on proprietary facial motion: hand-animated characters from production films and performance-captured motion for live-action characters. The animated datasets ran from 50,526 to 100,478 shapes, the live-action ones from 679 to 1,010. The authors thank Disney/Pixar for the data and note that CANRig was not used in making Pixar films.

## What the paper reports

Training took about an hour on an NVIDIA RTX 4090 graphics card. Computing a new face shape took 9 milliseconds on lower-resolution animation meshes and 23 milliseconds on high-resolution live-action meshes. The authors compare CANRig with Shape Transformer, the earlier method closest to it in input type, because it also rebuilds a full face from a sparse set of handles. On test faces held back from training for three live-action subjects, CANRig's average distance from the target face was 0.285, 0.326 and 0.163 millimetres, against 0.652, 0.663 and 0.405 for Shape Transformer. The authors call this two to three times lower error, with 1 hour of training against 14.

The paper shows production-style uses, including editing a single frame of a captured performance and replacing mouth shapes across a sequence for dubbing. The authors say CANRig is being tested for production. Artist feedback they quote praises handles that can be moved in ways normal controls cannot offer and deformations that are "highly specific to the actor", but notes that areas such as the eyelids may need a cleanup pass and that the data-driven rig is "a little opaque". Building complex poses from scratch can still mean managing many handles, and very extreme poses remain difficult.

For viewers, the work sits behind the screen. It concerns how much fine control artists keep over a face whose movement is learned from data: hand animation for animated characters, and an actor's captured performance for live-action ones.

## Sources

- [Disney Research Studios: CANRIG: Cross-Attention Neural Face Rigging with Variable Local Control](https://studios.disneyresearch.com/2026/04/04/canrig-cross-attention-neural-face-rigging-with-variable-local-control/), 4 April 2026
- [Mohammadi, Weiss, Buhmann, Ciccone, Sumner, Bradley, Guay: CANRIG (PDF)](https://studios.disneyresearch.com/app/uploads/2026/03/CANRIG-Cross-Attention-Neural-Face-Rigging-with-Variable-Local-Control-Paper.pdf), Computer Graphics Forum 45(2), 2026
- [Computer Graphics Forum: CANRIG, doi:10.1111/cgf.70426](https://doi.org/10.1111/cgf.70426), published online 30 April 2026

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
