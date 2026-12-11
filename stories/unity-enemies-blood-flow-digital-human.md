# Unity's Enemies demo drove blood flow in a digital face as it moved and talked

For its 2022 Enemies teaser, Unity's Demo team built tension tech so skin blood flow changes as the digital actress moves and talks.

When Unity's Demo team built the digital woman at the center of its 2022 teaser *Enemies*, it had to make her skin react to her own face: blood flow that shows as she moves and talks. In a [Unity blog post of 21 March 2022](https://unity.com/blog/news/introducing-enemies-the-latest-evolution-in-high-fidelity-digital-humans-from-unity), Silvia Rasheva of the Demo team describes how the team developed "tension tech" to drive that effect, alongside work on eyes, hair and skin, all rendered in real time at 4K resolution.

## A different face, a different set of problems

*Enemies* followed the team's earlier short film *The Heretic*, whose digital hero was a man named Gawain. For the new project, the post says, the team chose an actress in her 40s, someone who fit the role and also brought "a new level of technical challenges." A person with different features and a different ethnicity raised problems the team had not tackled with Gawain.

The skin was the first. According to the [same post](https://unity.com/blog/news/introducing-enemies-the-latest-evolution-in-high-fidelity-digital-humans-from-unity), lighter skin is more transparent, so blood flow has a more visible effect on her face as she moves and talks. The team's answer, in the post's words: "we developed tension tech to drive it." Her wrinkles were more pronounced too, and the post says they needed special attention from a shading and lighting point of view.

The list goes on with smaller details. The team boosted the realism of the eyes by adding a caustic. Facial "peach fuzz," or vellus hair, was made possible by moving Unity's Skin Attachment system to the GPU. And the character got long hair, handled by a new strand-based hair system that the post describes as an integrated solution for authoring, skinning, simulating and rendering hair.

## Why small signals matter

The post says the team's efforts went in three directions: a solution for hair, more realism in the face, and doing both inside a real piece of content. It treats realism in a face as a matter of many details working together: skin that responds to tension, wrinkles that catch light correctly, eyes and fine hair. The team says the demo used the full feature set of Unity's High Definition Render Pipeline, together with ray tracing and NVIDIA's DLSS.

The post is the team's own account of its goals and methods. It does not report a test of whether viewers judge the character as real, and it makes no claim of that kind. What it documents is where a studio thought the effort had to go to move a real-time face closer to photorealism.

The team said it would share the technology with developers: a Digital Human 2.0 package with the updates since *The Heretic*, and the strand-based hair system on GitHub. The demo was shown at the Game Developers Conference, held 21 to 25 March 2022.

## Sources

- [Unity: Introducing Enemies: The latest evolution in high-fidelity digital humans from Unity](https://unity.com/blog/news/introducing-enemies-the-latest-evolution-in-high-fidelity-digital-humans-from-unity), 21 March 2022

*Correction, 28 November 2026. An obsolete note about an image was removed.*

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
