# Hand-drawn avatar shows less drift at the collar in a simulation

In a test of two ways to animate a hand-drawn character, the artist reports that peak drift at the collar fell from about 5.2 pixels to 0.7.

The artist behind a hand-drawn avatar [reports less slippage where the character’s neck meets the collar of a hoodie](https://github.com/fruly-ZERO/vtube-avatar-public/blob/48d091105dbe17250e8b0abc41d09d360f8a66fb/docs/status.md). The test tracked two points, one on the neck and one on the fabric, through the same simulated movements. The maximum drift between them fell from about 5.2 pixels in version 10 to 0.7 in version 11, measured in pixels of the original drawing.

The artist, who goes by fruly-ZERO on GitHub, [posted the code and test notes on 1 January](https://github.com/fruly-ZERO/vtube-avatar-public/commit/48d091105dbe17250e8b0abc41d09d360f8a66fb). In the [project introduction](https://github.com/fruly-ZERO/vtube-avatar-public/blob/48d091105dbe17250e8b0abc41d09d360f8a66fb/README.md), the artist describes drawing the character for livestreams and using Codex to turn 34 layers of artwork into a model for VTube Studio, an app that animates the character as the performer moves.

## A head turn in two parts

Imagine turning your head to look over your shoulder. What should move with your chin, and what should stay with your hoodie?

In [version 11](https://github.com/fruly-ZERO/vtube-avatar-public/blob/48d091105dbe17250e8b0abc41d09d360f8a66fb/docs/status.md), turning the head no longer pulls directly on the hoodie or the base of the neck. The artist gave the shoulders, chest and waist a shared set of controls. The upper edge of the neck follows the head while the lower edge moves with the body. The eyes and mouth still use the controls from version 10.

The [test program](https://github.com/fruly-ZERO/vtube-avatar-public/blob/48d091105dbe17250e8b0abc41d09d360f8a66fb/scripts/replay.py) puts both versions through a sequence of turns and tilts, with the body following the head after a short, fixed delay. The program first marks the positions of the two points with the character at rest. At 121 moments in the sequence, it checks how far and in which direction each point has moved from that starting position.

If the two points move the same distance in the same direction, the difference at that moment is zero. The [program reports the largest difference](https://github.com/fruly-ZERO/vtube-avatar-public/blob/48d091105dbe17250e8b0abc41d09d360f8a66fb/scripts/replay.py) it finds over the full sequence. That number alone cannot tell a viewer whether a gap ever opened up between neck and hoodie.

## What happens on camera?

The [artist’s instructions for a live check](https://github.com/fruly-ZERO/vtube-avatar-public/blob/48d091105dbe17250e8b0abc41d09d360f8a66fb/docs/status.md) ask the performer to turn slowly from side to side and watch for the shoulders and chest moving before the head. In this setup, VTube Studio uses the angles of the performer’s face to estimate how the body moves. It has no direct reading of which way the performer’s shoulders point.

According to the [project introduction](https://github.com/fruly-ZERO/vtube-avatar-public/blob/48d091105dbe17250e8b0abc41d09d360f8a66fb/README.md), the artist has yet to verify how well the character follows a real face or how it looks on a livestream. The public files leave out the artwork, the model and the local test logs. Readers can inspect how the program calculates the score, but the download alone gives them no way to repeat the comparison on this character.

## Sources

- [fruly-ZERO on GitHub: Version 11 shoulder, neck and torso test notes](https://github.com/fruly-ZERO/vtube-avatar-public/blob/48d091105dbe17250e8b0abc41d09d360f8a66fb/docs/status.md), 1 January 2027 (UTC)
- [fruly-ZERO on GitHub: Release of the Live2D animation and test code](https://github.com/fruly-ZERO/vtube-avatar-public/commit/48d091105dbe17250e8b0abc41d09d360f8a66fb), 1 January 2027 (UTC)
- [fruly-ZERO on GitHub: Project introduction and scope of testing](https://github.com/fruly-ZERO/vtube-avatar-public/blob/48d091105dbe17250e8b0abc41d09d360f8a66fb/README.md), 1 January 2027 (UTC)
- [fruly-ZERO on GitHub: Motion replay and measurement code](https://github.com/fruly-ZERO/vtube-avatar-public/blob/48d091105dbe17250e8b0abc41d09d360f8a66fb/scripts/replay.py), 1 January 2027 (UTC)

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
