# Roblox described the engineering behind its face-driven avatars

A 2023 Roblox engineering post explained tracking faces on the player's own device and turning facial actions into avatar expressions.

Roblox set out in a [December 2023 newsroom post](https://about.roblox.com/newsroom/2023/12/inside-tech-solving-avatar-facial-expressions) how it lets a player's face drive the expressions of their avatar. Ian Sachs, an engineering manager at the company, described the main constraint: the facial tracking has to run in real time on the user's own device.

## Tracking on the device

In the [Roblox account](https://about.roblox.com/newsroom/2023/12/inside-tech-solving-avatar-facial-expressions), Sachs treated this as a performance problem. The tracking happens locally and live, so it has to fit within what the player's device can do.

## Facial actions as controls

Between the tracked face and the avatar sits a set of facial-action controls. Those controls drive the avatar's expressions. Roblox named the labels needed to train such a system as one of the challenges.

## The creator side

A separate problem sits with creators. Building an avatar head that can move, and rigging it so the controls have something to act on, is work that happens on the creator's side, apart from the tracking itself.

## What this covers

The post is a technical description from Roblox, not an independent evaluation. It describes facial actions mapped to avatar controls. This report does not treat that as emotion recognition and makes no claim about accuracy.

## Sources

- [Roblox Newsroom: inside the tech behind avatar facial expressions](https://about.roblox.com/newsroom/2023/12/inside-tech-solving-avatar-facial-expressions), 29 December 2023

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
