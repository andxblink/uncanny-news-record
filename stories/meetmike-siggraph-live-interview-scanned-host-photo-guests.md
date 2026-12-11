# MeetMike: a live digital host interviewed guests at SIGGRAPH 2017

A real-time digital version of fxguide's Mike Seymour hosted interviews in a virtual Sydney set, with guest avatars built from single photos.

At the 2017 SIGGRAPH conference in Los Angeles, a digital version of Mike Seymour, driven by tracking of his own face, interviewed guests inside a virtual set modelled on Sydney. The account comes from Seymour himself, a co-founder of fxguide, who described the project in a [first-person report on fxguide](https://www.fxguide.com/fxfeatured/real-time-mike/). People at the show could follow the interviews through a VR headset or watch them on a big screen.

## Who built which part

The project combined work from several groups, [Seymour writes](https://www.fxguide.com/fxfeatured/real-time-mike/). His own face was based on Light Stage scans made at USC's Institute for Creative Technologies, and data on his eyes came from Disney Research Zurich. Cubic Motion tracked and solved the faces in real time, 3Lateral built the facial rigs, and Unreal Engine produced the rendering.

The guests were handled differently: Loom.ai reconstructed each guest avatar from a single still photograph. The set-up therefore put a heavily scanned digital host next to guests whose digital faces began as one picture.

## Two configurations, two frame rates

The report describes two separate set-ups, and their numbers should not be mixed. fxguide's posted clip came from a single PC rendering 30 frames each second. For visitors at SIGGRAPH, the stereo VR version needed nine computers kept in sync and reached 90 frames each second.

## What the report does not cover

The team intended to study how people accept a digital human in this kind of conversation, according to [the fxguide account](https://www.fxguide.com/fxfeatured/real-time-mike/). The report contains no results from viewers, so it says nothing about whether audiences found the host convincing, comfortable to watch or hard to tell from the real Seymour.

## Why it matters

MeetMike put a tracked digital face into a live exchange with other people, in front of an audience. It also shows how unequal the inputs behind synthetic faces could be within one event: laboratory scans and eye data for the host, a single photo for each guest.

## Sources

- [fxguide: Mike Seymour's account of the real-time MeetMike project](https://www.fxguide.com/fxfeatured/real-time-mike/), Mike Seymour, 2017-07-31

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
