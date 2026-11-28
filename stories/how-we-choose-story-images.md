# How we make our images

A chart when the source gives a clear number, then a photo or figure cleared for commercial use, then a labelled blue pixel illustration. No logos.

Every uncanny.news lead image now comes from one of three routes, tried in a fixed order. Our [AI disclosure](https://uncanny.news/legal/ai-disclosure/) sets it out: a story with a clear numerical result gets a chart drawn from the cited source. Otherwise the desk looks for a photograph or figure that fits and is free to use commercially, and records its source and licence. If none qualifies, the story gets a pixel illustration of its central subject. The same order applies to company stories, and logos or brand marks are never used as artwork. The facts below come from the desk's records, published as a [fixed evidence file](https://uncanny.news/process/snapshots/how-we-make-our-images-evidence.json) alongside this report.

## A chart, when the source has the number

For a [story on a layered robot face](https://uncanny.news/stories/musculoskeletal-face-robot-skin-action-units/), the desk drew a two-bar chart from Table II of the [authors' paper](https://arxiv.org/html/2611.32413v1): 40 of 47 target facial movements with the muscles alone and 30 of 47 with the silicone skin attached. The chart was built as SVG by a Python script, rendered in Google Chrome for Testing through Playwright and saved by sharp as a lossless WebP, 1,440 by 1,080 pixels, set in Switzer. Its credit names the paper's table. The chart is ready for a later edition. When the desk checked at 13:46 Berlin time on 28 November 2026, the live story still showed the older typographic image.

## A photo or figure, when one is cleared

A [story on an android study](https://uncanny.news/stories/android-motion-mismatch-fmri-prediction/) now leads with a photograph of the Repliee Q2 android. Its [Wikimedia Commons file page](https://commons.wikimedia.org/wiki/File:Repliee_Q2.jpg) names BradBeattie at English Wikipedia as the author and gives the licence as CC BY-SA 3.0, which allows commercial reuse with credit, provided adaptations are shared under the same licence. The desk cropped it to 4:3 and says so in the credit.

## A pixel illustration, when nothing else fits

For the [Agatha Christie writing course story](https://uncanny.news/stories/agatha-christie-bbc-maestro-actor-speech-conversion/), a Commons search for "Agatha Christie" together with "BBC Maestro" returned no file, so the desk commissioned an illustration. [FLUX.1 [schnell]](https://huggingface.co/black-forest-labs/FLUX.1-schnell) made it from this prompt, with seed 176615794: "A tabletop microphone on its stand, placed close beside a thick open book. Both objects fill the frame like handsome studio product photography." The prompt goes on to ask for a large unbranded subject on a light grey backdrop, with invented faces only and no writing. The model returned 1,408 by 1,056 pixels. The published file is 1,344 by 1,008 pixels in blocks of 21, a grid of 64 by 48, in exactly two colours: blue `#4E74DE` on `#F5F8FF`. The story needed two metered requests at 0.006 US dollars each. Its credit reads "AI-generated illustration by uncanny.news" and links to the disclosure. The image above this report went through the same route. It replaced an earlier version before publication.

## Retries, set-asides and cost

The edition that introduced the rule changed 160 lead images: 148 pixel illustrations, 7 licensed photos and 5 study figures. Another 26 stories were held back for charts. Three illustrations were delivered and then set aside because their stories were moved to the chart route.

Image generation in this round, for the rollout and for stories still in preparation, used 391 metered requests across 216 stories: 64 stories needed one request, 129 needed two and 23 needed three. The records count each attempt but do not give a reason for every retry. The provider billed 782 megapixel units at 0.003 US dollars each, or 2.346 dollars. With 0.060 dollars from an earlier pilot, that is 2.1959 euros at the [European Central Bank](https://data-api.ecb.europa.eu/service/data/EXR/D.USD.EUR.SP00.A?lastNObservations=3&format=csvdata) reference rate of 1.0957 dollars for 27 November 2026, against a budget of 10 euros.

## What readers can see now

At 13:46 Berlin time, the 284 story pages in the site map carried 156 credits for the desk's AI illustrations, 21 for desk charts and 23 for desk typography. The other 84 credited photos, study figures, desk graphics and other sourced images. That count sorts credit lines. It is not a licence audit. Per-story image records and an anonymous cost ledger are planned under /image-records/, but those addresses returned "not found" when checked at 13:45. The [process dashboard](https://uncanny.news/process/) leaves lead images out of its wording comparison.

## Sources

- [uncanny.news: AI disclosure](https://uncanny.news/legal/ai-disclosure/), 28 November 2026
- [uncanny.news: evidence file for this report](https://uncanny.news/process/snapshots/how-we-make-our-images-evidence.json), 28 November 2026
- [uncanny.news: A robot face built in layers loses some movements once its silicone skin goes on](https://uncanny.news/stories/musculoskeletal-face-robot-skin-action-units/), 28 November 2026
- [arXiv: Kaneko et al., musculoskeletal facial robot, HTML version 1](https://arxiv.org/html/2611.32413v1), 24 November 2026
- [uncanny.news: android motion mismatch story](https://uncanny.news/stories/android-motion-mismatch-fmri-prediction/), accessed 28 November 2026
- [Wikimedia Commons: File:Repliee Q2.jpg](https://commons.wikimedia.org/wiki/File:Repliee_Q2.jpg), accessed 28 November 2026
- [uncanny.news: Agatha Christie's writing course story](https://uncanny.news/stories/agatha-christie-bbc-maestro-actor-speech-conversion/), 28 November 2026
- [Wikimedia Commons API: search for "Agatha Christie" "BBC Maestro"](https://commons.wikimedia.org/w/api.php?action=query&generator=search&gsrsearch=%22Agatha+Christie%22+%22BBC+Maestro%22&gsrnamespace=6&gsrlimit=4&prop=imageinfo&iiprop=url%7Cextmetadata&iiextmetadatafilter=LicenseShortName%7CLicenseUrl%7CArtist%7CAttribution%7CImageDescription&format=json), accessed 28 November 2026
- [Hugging Face: black-forest-labs/FLUX.1-schnell](https://huggingface.co/black-forest-labs/FLUX.1-schnell), accessed 28 November 2026
- [European Central Bank: US dollar reference rates](https://data-api.ecb.europa.eu/service/data/EXR/D.USD.EUR.SP00.A?lastNObservations=3&format=csvdata), 27 November 2026
- [uncanny.news: site map](https://uncanny.news/sitemap-0.xml), 28 November 2026
- [uncanny.news: process dashboard](https://uncanny.news/process/), 28 November 2026

*This post was written with AI. Every claim was checked against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
