# Digital Ira: USC and Activision's 2013 bid for a real-time digital actor

Digital Ira aimed to render a scanned actor's face in real time, in close-up and from any angle. Much of the preparation still ran offline.

Five years after Digital Emily, the USC Institute for Creative Technologies teamed up with the game publisher Activision on a different target: a photoreal digital face rendered in real time. The [Digital Ira project page](https://vgl.ict.usc.edu/Research/DigitalIra/), presented at SIGGRAPH 2013, sets out the goal and the pipeline behind it.

## What changed since Emily

The page is direct about the earlier project's limits. It says Emily was rendered offline, showed only the front of the face and never appeared in a tight close-up. For Ira, the team set out to build a digital human that could be viewed from any angle and under any lighting, perform from captured video even in close-up, and run inside "a game-ready production pipeline."

## Scans, video and an offline solver

The team scanned the actor in thirty high-resolution expressions using the lab's Light Stage X system, then picked eight of them for the real-time rendering. To capture a performance, it filmed the actor delivering improvised lines from several camera angles at 30 frames per second. That figure describes the capture, not the speed of the final rendering.

Turning that video into animation did not happen live. According to the page, an "offline animation solver" compared the video frames with the eight expression scans and worked out, frame by frame, how to blend them to approximate the performance. The result was then mapped onto a lighter mesh of the kind games use.

"Real-time" therefore refers to the final display. At run time the renderer combined detail taken from the high-resolution scans with effects that imitate how light behaves in skin and eyes. USC lists, among others, light scattering beneath the skin, refraction in the eyes and ambient shadows.

## What the page leaves open

USC described Digital Ira as a continuing project, with further work planned on several dynamic effects of the face. The page reports no viewer test of whether audiences could tell the rendered face from the actor, and it does not claim to be the first project of its kind.

## Why it matters

Digital Ira aimed past a finished film shot, at a face meant to be seen from any angle and in any light inside a game pipeline. The page also shows how much human input that still required: thirty scanned expressions, an actor's improvised performance, and offline processing before anything ran in real time. A live synthetic face, in this account, is the end of a long chain of recorded human material.

## Sources

- [USC Institute for Creative Technologies: Digital Ira: Creating a Real-Time Photoreal Digital Actor](https://vgl.ict.usc.edu/Research/DigitalIra/), SIGGRAPH 2013

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
