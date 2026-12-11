# Speech alone leaves part of a digital face undecided, NVIDIA researchers found

A 2017 NVIDIA and Remedy paper drove a 3D face from audio and added a learned code for the expression that sound cannot explain.

A voice recording does not contain everything a face does while speaking. That was the starting point of a machine learning method presented at SIGGRAPH 2017 by Tero Karras, Timo Aila, Samuli Laine, Antti Herva and Jaakko Lehtinen. Their paper, listed on [NVIDIA Research's publication page](https://research.nvidia.com/publication/2017-07_audio-driven-facial-animation-joint-end-end-learning-pose-and-emotion), describes a network that drives 3D facial animation from audio in real time and with low latency, and that learns a separate code for the variation in expression that "cannot be explained by the audio alone."

## From sound waves to a moving face

According to the [abstract](https://research.nvidia.com/publication/2017-07_audio-driven-facial-animation-joint-end-end-learning-pose-and-emotion), the deep neural network learns a mapping from input waveforms to the 3D vertex coordinates of a face model. In plain terms, it takes the raw sound of speech and outputs the positions of the points that make up a digital face.

The training data was small. The authors trained the network with 3 to 5 minutes of high-quality animation data captured with traditional, vision-based performance capture methods. Herva is listed with Remedy Entertainment, a game studio. Lehtinen is listed with NVIDIA and Aalto University.

## The part the audio cannot settle

The paper treats facial expression as only partly determined by sound. Alongside the mapping, the network "simultaneously discovers a compact, latent code" that separates out variations in facial expression which the audio does not explain. When the trained system runs, the authors say, this latent code can serve as an intuitive control for the emotional state of the animated face.

That makes the expression an input chosen by whoever uses the system. The code steers the digital face. It is not a reading of the speaker's actual emotion, and the paper's summary does not claim that the system detects how a speaker feels.

## One actor, other voices

The authors state that their primary goal was to model the speaking style of a single actor. Even so, they report that the model gives "reasonable results" when driven with audio from other speakers with a different gender, accent or language, which they say they demonstrate with a user study. The publication page does not give the study's figures, so its size and scores are not reported here.

The authors list in-game dialogue, low-cost localization, virtual reality avatars and telepresence as uses.

## Why it matters

The paper separates two things a viewer sees in a talking digital face: what the audio drives, and expression the audio leaves open. In this system the second part came from a learned control that a person sets, not from the speaker.

## Sources

- [NVIDIA Research: Audio-Driven Facial Animation by Joint End-to-End Learning of Pose and Emotion](https://research.nvidia.com/publication/2017-07_audio-driven-facial-animation-joint-end-end-learning-pose-and-emotion), SIGGRAPH 2017, 30 July 2017

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
