# Five artists at Giantstep built Vincent, a real-time digital human

Korean studio Giantstep told Epic Games how a five-artist team built Vincent, using an added camera and deep learning to drive the face live.

A photorealistic digital human that moves with an actor's face in real time was built by a team of five at the Korean studio Giantstep, according to an [Epic Games spotlight of 17 October 2019](https://www.unrealengine.com/en-US/spotlights/meet-vincent-a-real-time-digital-human-created-in-house-by-a-team-of-just-five). The character, Vincent, came from the studio's R&D arm, GxLab. The team, Epic writes, drew five artists from Giantstep's existing staff and identified three key challenges: skin shading, facial expression and an efficient pipeline.

## Getting a capture rig to work live

One challenge concerned facial capture. Sungku Kang, Giantstep's Director of Research and Development, told [Epic](https://www.unrealengine.com/en-US/spotlights/meet-vincent-a-real-time-digital-human-created-in-house-by-a-team-of-just-five) that most solutions the team evaluated were built for offline rendering, were of video-game quality, or relied on the iPhone's facial capture, which limited detail and customization.

The team chose Vicon Cara, a head-mounted camera rig that uses four cameras at the front to capture the positions of markers on the face and translate them into three-dimensional data. Kang said most solutions at the time only scanned two-dimensional positions of facial landmarks, so Cara's three-dimensional capture made it a good choice. The catch, Kang added, was that Cara is built for offline rendering, so real-time data transfer did not work out of the box.

Giantstep's answer was to add a fifth camera. During capture, video from the extra camera was saved separately and paired with the 3D marker positions Cara calculated. That pairing became training data for a neural network that infers 3D marker locations from a 2D image. The spotlight says machine learning was also used to emphasize facial expressions and to set blend shape weights. Kang said the team was encouraged that machine learning, used well, can help a small team overcome its limitations.

## Learning from an existing digital human

The team also leaned on *Meet Mike*, a digital human sample from Epic. Exploring that asset, the spotlight says, gave the team information on how to express fine facial hairs and what data the final hair shape needs. It used that sample as a template for a Maya hair export tool, which it then expanded with features unique to Vincent. Mike's skin shaders also guided how to divide the face into areas and blend them.

For skin, Kang credited Unreal Engine features such as Transmission and Dual Lobe Specularity for bringing Vincent's skin "up to offline rendering levels without any additional development." Automation through Maya and Unreal Engine plugins, Kang said, cut tasks that had taken a full day to a few minutes.

## Why it matters

The account shows a small studio reaching for real-time faces by combining a commercial capture rig, machine learning and an engine vendor's public samples. Its quality claims are the studio's own and Epic's, published on Epic's site. The spotlight reports no viewer study of how real Vincent looks. Giantstep presented its work at Epic's booth at SIGGRAPH 2019.

## Sources

- [Unreal Engine: Meet Vincent: a real-time digital human created in-house by a team of just five](https://www.unrealengine.com/en-US/spotlights/meet-vincent-a-real-time-digital-human-created-in-house-by-a-team-of-just-five), 17 October 2019, read via an [Internet Archive copy](https://web.archive.org/web/20240224033233/https://www.unrealengine.com/en-US/spotlights/meet-vincent-a-real-time-digital-human-created-in-house-by-a-team-of-just-five) because the live page refused automated access

*Correction, 28 November 2026. An earlier version called facial capture the hardest choice.*

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
