# HeyGen names Avatar 6 as the default for eligible API video requests

HeyGen lists Avatar 6 as the default from 1 January for eligible requests that omit the engine, but producers can still choose Avatar IV.

HeyGen has [named Avatar 6 as the default](https://developers.heygen.com/docs/changelog) for animating a digital presenter from 1 January 2027. It replaces Avatar IV in the company’s instructions for [single videos](https://developers.heygen.com/docs/reference/create-video) and [batch orders](https://developers.heygen.com/docs/reference/create-video-batch) when the account has access to Avatar 6 and the request leaves out the engine.

The engine makes the presenter move and shapes the mouth to match the audio. In [HeyGen’s programming interface, or API](https://developers.heygen.com/docs/reference/create-video), the program ordering a video can specify whose face to show and leave it to HeyGen to decide how to animate it.

Take a series of weekly lessons. A producer could keep the same presenter, change just the script and send the next lesson in January. Under [HeyGen’s new rule](https://developers.heygen.com/docs/changelog), the software could now use a different engine even though nobody on the production team chose a new one.

## When the choice stays with the producer

HeyGen’s [single video instructions](https://developers.heygen.com/docs/reference/create-video) and [batch instructions](https://developers.heygen.com/docs/reference/create-video-batch) give the January date for two kinds of request. One uses a saved avatar. The other starts with an image of a face. HeyGen calls each version of a saved presenter a look. It tells developers to check the list of engines that the particular look supports.

The [batch service](https://developers.heygen.com/docs/reference/create-video-batch) accepts up to 100 videos at once. The program can choose an engine for each avatar or image in the batch. For a single video or a batch item, producers can [keep Avatar IV](https://developers.heygen.com/docs/changelog) by specifying `avatar_iv` as the engine type.

The choice matters for gestures. For a photo avatar, [HeyGen says](https://developers.heygen.com/docs/reference/create-video) Avatar 6 rejects the setting that controls expressiveness in Avatar IV. Avatar 6 has a separate control that the company says can reduce the size and frequency of gestures and soften facial expressions.

## Where the instructions differ

For videos assembled from scenes in Studio, the [single video reference](https://developers.heygen.com/docs/reference/create-video) and the [batch reference](https://developers.heygen.com/docs/reference/create-video-batch) still list Avatar IV as the default for an avatar within a scene. Cinematic Avatar, which builds a shot from a written description and reference material, has its own model selection. Both pages give its default as `seedance_2`.

The [single video page](https://developers.heygen.com/docs/reference/create-video) also still calls Avatar IV the default in its introduction. Its detailed engine entries give the January date, in line with [HeyGen’s change notice](https://developers.heygen.com/docs/changelog). The company’s [changelog feed dates that notice to 10 December 2026](https://developers.heygen.com/docs/changelog/rss.xml). Those pages give no time zone for the 1 January change or confirmation that the switch reached every eligible account.

In a [November report](https://www.heygen.com/research/avatar-6-model), HeyGen described asking viewers to judge whether clips showed real footage or an AI presenter. The [default change](https://developers.heygen.com/docs/changelog) tells producers which engine to expect. It offers no new evidence about whether viewers can tell the difference.

## Sources

- [HeyGen: Changelog, Avatar Engine Updates](https://developers.heygen.com/docs/changelog), December 2026
- [HeyGen: Changelog feed, Avatar Engine Updates](https://developers.heygen.com/docs/changelog/rss.xml), 10 December 2026
- [HeyGen: Create Video](https://developers.heygen.com/docs/reference/create-video), accessed 1 January 2027
- [HeyGen: Create Video Batch](https://developers.heygen.com/docs/reference/create-video-batch), accessed 1 January 2027
- [HeyGen Research: Avatar 6: Talking Avatars That Are More Like You](https://www.heygen.com/research/avatar-6-model), 17 November 2026

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
