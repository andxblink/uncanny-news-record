# Disney and ETH researchers captured the eye as three different materials

A 2014 Disney Research paper reconstructed the sclera, cornea and iris separately, because each part of the eye looks and behaves differently.

Digital eyes are often built from a generic template. A 2014 paper from Disney Research and ETH Zürich argued that this misses something, and proposed a capture system that rebuilds each visible part of a real eye on its own terms. The work, presented at ACM SIGGRAPH Asia 2014 and listed on the [Disney Research Studios publication page](https://studios.disneyresearch.com/2014/11/19/high-quality-capture-of-eyes/) states that there is "a lot of individuality to every eye."

The authors are Pascal Berard, Derek Bradley, Maurizio Nitti, Thabo Beeler and Markus Gross, with affiliations at Disney Research and ETH Zürich.

## Three parts, three problems

According to the [abstract](https://studios.disneyresearch.com/2014/11/19/high-quality-capture-of-eyes/), the system reconstructs all the visible parts of the eye: the white sclera, the transparent cornea and the coloured iris, which deforms non-rigidly.

These parts do not look alike to a camera. The sclera is opaque and white. The cornea is transparent, so the system reconstructs its shape from LED reflections on its surface combined with how it refracts the iris behind it. The iris changes shape as the pupil opens and closes. The researchers write that the components "exhibit very different appearance properties." Their answer is a hybrid reconstruction method that handles each part individually while respecting how the parts depend on one another.

The result, the abstract says, is a complete model of both shape and texture that changes over time, which the authors describe as captured at an unprecedented level of detail.

## Built for digital humans

The team frames the work as a tool for graphics. The captured eyes, the authors write, will "enable the creation of more believable digital humans." They also name possible uses outside computer graphics, such as ophthalmology. The page offers a downloadable eye capture dataset alongside the paper.

The authors go further and say they expect the findings to change their field's current assumptions about human eyes, and the way eyes are modelled in the future. That is the researchers' own expectation, not a measured outcome.

## What the paper does and does not show

The publication describes how to acquire eye detail. It does not report a test of whether viewers judge a digital face as more real when its eyes are captured this way. Detail in a model and a viewer's sense of presence are separate questions, and the abstract addresses only the first.

Even so, the paper makes a point that matters for anyone judging synthetic faces. Eyes draw attention, and a convincing eye is not one surface but several materials, each of which light treats differently. A digital eye that renders the cornea, sclera and iris with one shortcut leaves differences that a capture system like this one was designed to record.

## Sources

- [Disney Research Studios: High-Quality Capture of Eyes](https://studios.disneyresearch.com/2014/11/19/high-quality-capture-of-eyes/), ACM SIGGRAPH Asia 2014, 19 November 2014

*Correction, 28 November 2026. An earlier version said a camera sees through the cornea rather than its surface. The system uses reflections on the corneal surface as well as refraction.*

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
