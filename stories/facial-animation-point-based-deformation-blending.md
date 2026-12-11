# KAIST's PDB moves expressions between different 3D faces with fewer surface artifacts

A preprint describes a retargeting method that carries expressions onto another mesh via 512 control points, handling 11,649 frames in 50 seconds.

Researchers at KAIST's Visual Media Lab describe a method for transferring a facial performance from one 3D face onto another, even when the two meshes are built differently, while avoiding the bumps and cross-talk between facial regions that earlier methods can introduce. The preprint, [PDB: Point-Based Deformation Blending for Facial Animation Retargeting](https://arxiv.org/abs/2610.08672v1), was submitted to arXiv on 6 October 2026 by Sihun Cha, Hyeonseung Shin, Suah Yu and Junyong Noh. It is posted on arXiv as a preprint.

## The problem

Retargeting takes an expression captured on one face, such as an actor's scan, and reproduces it on another, such as a digital character. Methods that work across meshes with different structures have to preserve the intended expression without damaging the surface. According to the [paper](https://arxiv.org/pdf/2610.08672v1), approaches that predict a displacement for every vertex can produce surface noise, while methods built on per-triangle Jacobians can couple facial regions that should move independently.

PDB summarises each source expression as a small set of deformed control points, 512 in the authors' setup. A second network looks only at the target face in its neutral pose and predicts how strongly each control point should influence each part of that face. The weights are computed once per target face and reused for every frame. The final mesh is then a simple matrix product of the weights and the control points, with no learned decoder and no global reconstruction step. The model was trained only on faces reproducing their own expressions, so it needs no paired examples of the same expression on different people.

## What the paper reports

The authors compared PDB with two recent methods, NFR and NFS, and with a third baseline, NC. They report the lowest average errors of the four methods when a face replays its own expressions and when an expression travels to another face and back. In a separate test that rebuilds a face in its neutral pose, NFS had a slightly lower error than PDB. The authors also report better preservation of local surface structure than the dense displacement method they evaluated.

PDB was also faster end to end. On a Multiface test sequence of 11,649 frames, it took 50 seconds, against 2 minutes 29 seconds for NFS and 17 minutes 32 seconds for NFR. Unlike PDB, the other two need mesh-specific preprocessing, which the authors say added about 15 seconds.

In a user study with 30 participants, 14 of whom had experience in animation or digital content creation, people watched 28 clips. PDB was chosen most often as the method that best preserved the source expression, and it received the highest visual quality scores on a 1 to 5 scale, both when a face replayed its own expressions and when expressions moved to a different identity. The paper also shows retargeting onto stylised faces with very different proportions.

## Limits

The authors write that wrinkles and abrupt movements "may not be fully captured". The model tends to place control points where faces deform most, around the eyes and mouth, so subtle details that vary between people are often missed. They used 512 control points as a heuristic, not an optimised value.

## Why it matters

Retargeting is the step that puts a captured performance onto a different face, including stylised characters. The paper's focus is on artifacts introduced in that step, surface noise and regions that move together when they should not, which can show up on the final face even when the expression itself is right. PDB's answer is to keep each control point's influence local and to rebuild the surface with one matrix product.

## Sources

- [arXiv: PDB: Point-Based Deformation Blending for Facial Animation Retargeting](https://arxiv.org/abs/2610.08672v1), submitted 6 October 2026
- [Cha, Shin, Yu, Noh: PDB (PDF)](https://arxiv.org/pdf/2610.08672v1), submitted 6 October 2026

*Correction, 10 December 2026. An earlier version said PDB had lower reconstruction errors than all compared methods. In the neutral reconstruction test, NFS had a slightly lower error.*

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
