# Disney Research gave an animatronic bust lifelike, interactive gaze

A 2020 IROS paper describes an animatronic bust that notices people, chooses how to look at them and moves its eyes and head in layered, lifelike ways.

Researchers at Disney Research built a gaze system for a humanoid animatronic bust that detects people around it, decides which of them deserve attention and responds with eye and head movement designed to look alive. Their paper, [Realistic and Interactive Robot Gaze](https://la.disneyresearch.com/publication/realistic-and-interactive-robot-gaze/), was published on 23 October 2020 for the IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS).

## An artistic goal

The authors set out an artistic aim: motion that looks lifelike and reacts to the people in front of the figure. Turning a head toward a target was only the starting point.

According to the [full paper](https://la.disneyresearch.com/wp-content/uploads/root.pdf), the bust has 19 degrees of freedom, of which the gaze system used only a subset. The team gave the figure a persona: an elderly man reading a book, who keeps getting distracted by people nearby. That role defines four behaviour states. The figure reads by default, glances briefly at someone, engages a person with full attention, or acknowledges someone with a nod.

## Layers of motion

The system works in steps. It perceives the people in its surroundings, picks out persons of interest based on salient actions, selects a gaze response and then carries out the motion.

The researchers borrowed mechanisms from biological systems. Attention habituation lets the figure lose interest in a stimulus over time. Saccades are the rapid jumps the eyes make: during mutual gaze, the eyes shift at random intervals of 0.1 to 0.5 seconds. Different actuators also move at different speeds, as different parts of a body do.

These pieces are stacked. Simple movements run in layers, and combining layers produces more complex responses.

## What the paper does not show

The paper describes a system, not a perception study. No result in it shows that observers mistook the bust for a person.

Its interest for questions of realness lies elsewhere. It treats the sense that a figure is alive as something built from timing, attention and small involuntary movements, not from appearance alone. The Disney work concentrates on how a figure looks at people, which of them it attends to and when its attention fades.

## Sources

- [Disney Research: Realistic and Interactive Robot Gaze](https://la.disneyresearch.com/publication/realistic-and-interactive-robot-gaze/), 23 October 2020
- [Disney Research: Realistic and Interactive Robot Gaze, full paper (PDF)](https://la.disneyresearch.com/wp-content/uploads/root.pdf), 2020

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
