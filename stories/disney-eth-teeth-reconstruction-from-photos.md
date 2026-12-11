# Disney and ETH researchers rebuilt a person's teeth from a few photos

A 2016 paper fitted a tooth model learned from dental scans to mouth photos, matching visible teeth and filling in hidden ones.

Teeth are a small part of a face, but they can be visible when a digital character speaks or smiles. A 2016 paper from Disney Research, ETH Zürich and the Max Planck Institute for Informatics presented a way to reconstruct a specific person's full tooth row from a sparse set of photographs of the mouth. The work appeared at ACM SIGGRAPH Asia 2016 and is listed on the [Disney Research Studios publication page](https://studios.disneyresearch.com/2016/11/11/model-based-teeth-reconstruction/).

The page lists seven authors, among them Chenglei Wu of ETH Zürich and Derek Bradley and Thabo Beeler of Disney Research.

## The gap in face capture

The [abstract](https://studios.disneyresearch.com/2016/11/11/model-based-teeth-reconstruction/) notes that image-based methods could already capture detailed geometry of whole faces and of regions such as hair, eyes and eyelids. The mouth cavity, and teeth in particular, had received very little attention.

That matters for realism. The authors write that accurate teeth are essential if a digital face is to show facial expressions realistically. At the time, they say, high-quality face animation relied on tooth row models created by tedious manual work. Dental intra-oral scanners existed, but the paper describes them as invasive, expensive, cumbersome to use and not readily available.

## A model fills in what the camera misses

The approach starts from a parametric tooth row prior learned from high-quality dental scans. In plain terms, the system has a statistical idea of what tooth rows look like before it sees any photo of the person.

A model-based reconstruction step then fits teeth to the photographs so that, in the authors' words, "visible teeth are accurately matched and occluded teeth plausibly synthesized." The second half of that sentence is the important one. Teeth hidden from the camera are not measured. They are filled in by the model so that the result is plausible.

The method works inside photogrammetric multi-camera setups used for whole faces. The abstract adds that it also allows teeth modelling from normal uncalibrated photographs and even short videos captured with a mobile phone.

## A graphics result, not a dental record

The paper presents a tool for digital faces. The tooth row it produces is partly observed and partly inferred, which is a sensible trade for animation but different from a scan made for diagnosis. The publication page makes no claim about clinical accuracy or treatment, and none is made here.

For viewers judging a synthetic face, the paper is a reminder of how much of a convincing digital human is reconstructed rather than recorded. A smile on screen can combine teeth that a camera saw with teeth a model predicted, and the two are meant to be indistinguishable.

## Sources

- [Disney Research Studios: Model-Based Teeth Reconstruction](https://studios.disneyresearch.com/2016/11/11/model-based-teeth-reconstruction/), ACM SIGGRAPH Asia 2016, 11 November 2016

*Correction, 28 November 2026. An earlier version said teeth show every time a character speaks or smiles.*

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
