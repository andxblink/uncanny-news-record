# In a PNAS study, people sorted AI faces from real ones at 48.2% accuracy

Three experiments found StyleGAN2 faces nearly impossible to tell from real photos, and rated slightly more trustworthy than real faces.

When 315 people were asked to sort photos of real faces from faces made by a neural network, they were right [48.2% of the time](https://pmc.ncbi.nlm.nih.gov/articles/PMC8872790/), close to the 50% expected from guessing. The finding comes from a study published on 14 February 2022 in the Proceedings of the National Academy of Sciences (PNAS) by Sophie J. Nightingale of Lancaster University and Hany Farid of the University of California, Berkeley. The title of the paper sums up the result: the synthetic faces could not be told apart from real ones, and people judged them more trustworthy.

## How the test worked

The researchers selected 400 faces made with StyleGAN2, a generative adversarial network. They chose a mix of 200 women and 200 men, a range of ages from children to older adults, and 100 faces each of people described as African American or Black, Caucasian, East Asian and South Asian. They kept only images with a mostly uniform background and no obvious rendering artifacts. The authors note that removing faces with obvious flaws makes the task harder for participants.

For each synthetic face, they found a matching real face from the dataset of 70,000 real faces used to train StyleGAN2, matched by gender, age, race and overall appearance. Participants were Amazon Mechanical Turk Master Workers. Each saw 128 images, one at a time, with unlimited time to answer.

## Three experiments

In the first experiment, 315 participants reached an average accuracy of 48.2%. White faces were the hardest synthetic faces to classify. The authors suggest this is because White faces are overrepresented in the StyleGAN2 training data, so the network renders them more realistically.

In the second experiment, 219 new participants first saw a short tutorial on rendering artifacts that can give a synthetic face away, and received feedback after every answer. Average accuracy rose to 59.0%. It did not improve over the course of the task: 59.3% for the first 64 faces and 58.8% for the second 64. The authors conclude that feedback helps only a little, probably because some synthetic faces contain no flaws a human eye can detect.

In the third experiment, 223 participants rated how trustworthy each face looked on a scale from 1 to 7. Real faces averaged 4.48 and synthetic faces 4.82. The paper puts the difference at 7.7%, a gap of 0.34 points on the scale, small but statistically significant. Smiling did not explain it: 65.5% of the real faces and 58.8% of the synthetic faces were smiling. The authors suggest synthetic faces may look more like average faces, which people tend to find more trustworthy.

## Past the valley

The paper's discussion makes a direct claim about the uncanny valley: synthetic faces, the authors write, "have emerged on the other side of the uncanny valley." They count this as a success for computer graphics and computer vision, and also warn that easy access to such images leads to problems, among them more convincing fake profiles online.

For anyone judging whether a face in a photo is real, the study's message is that the training and feedback it tested did not help much. Even trained, warned participants with instant feedback were right less than six times in ten. The authors argue for safeguards such as watermarks built into image and video synthesis networks, so that synthetic images can be identified downstream without relying on the human eye.

The study tested still images from one model, StyleGAN2. The anonymized stimuli and data are deposited in the Open Science Framework.

## Sources

- [PNAS via PubMed Central: AI-synthesized faces are indistinguishable from real faces and more trustworthy](https://pmc.ncbi.nlm.nih.gov/articles/PMC8872790/), 14 February 2022

*Correction, 28 November 2026. An earlier version gave the paper's 7.7% without the underlying 0.34-point gap and said looking harder did not help, although the study tested training and feedback.*

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
