# Google's SynthID Detector now reads Content Credentials, and HeyGen joins as a partner

Google's watermark checker now also reads C2PA provenance data, HeyGen is a new SynthID partner, and a Verify AI image API is out on Google Cloud.

Google's SynthID Detector, a public web tool for checking whether a file carries Google's hidden AI watermark, now also reads C2PA Content Credentials. Google [announced the change on 10 December 2026](https://blog.google/innovation-and-ai/technology/ai/new-updates-to-synthid-detector/). Content Credentials, defined by the Coalition for Content Provenance and Authenticity (C2PA), are cryptographically signed data in a file that, in the words of Google's [developer documentation](https://docs.cloud.google.com/gemini/platform/models/safety/verify-ai), assert its "origin, signing authority, generating model, and edit history". The same short post named HeyGen as a new SynthID partner and said Google Cloud had made a "Verify AI" API generally available for images.

## What changed on 10 December

According to Google, the Detector now checks uploaded images, video and audio for Content Credentials "alongside imperceptible SynthID watermarks" from Google and its partners, which it lists as OpenAI, NVIDIA, Kakao, Apple and "new partner HeyGen". The screenshot in Google's post shows both results for one image: a panel saying SynthID was detected and the media was made or edited with Google AI, and a second panel naming the company, Google LLC, and stating that generative AI had altered the image.

Three things in that list are not new. Checking images, video and audio arrived earlier. Google first showed the Detector in [May 2025](https://blog.google/innovation-and-ai/products/google-synthid-ai-content-detector/) as a portal for early testers, with a waitlist for journalists, media professionals and researchers. On [7 October 2026](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/synth-id-ai-content/) Google opened it to everyone, globally in English, for images, video and audio. That post, marked as updated on 29 October, now lists Apple among the partners; [9to5Google reported on launch day](https://9to5google.com/2026/10/07/google-synthid-ai-image-detector-launches-globally/) that Google said Apple Intelligence images would carry the watermark "soon". Reading Content Credentials is not new for Google either: at I/O 2026 it said this check was [rolling out in the Gemini app](https://blog.google/innovation-and-ai/technology/ai/google-io-2026-all-our-announcements/). What is new is that the Detector does both checks in one place, and that HeyGen joins the partners.

Google's post does not say which HeyGen products carry the watermark or from what date, and no separate HeyGen announcement could be found.

## Verify AI works differently

The Verify AI API is a separate product for developers. Google's documentation says it returns two independent signals for an image: a statistical score, from very low to very high, for how likely the pixels show generative AI characteristics, and any Content Credentials found in the file. The score is statistical: the documentation says it looks at pixel patterns, frequency anomalies and embedded generative signatures, and calls such detection models probabilistic. It does not mention SynthID by name. It accepts JPEG, PNG and WebP files. Although the blog post calls it generally available, the documentation says access is by allowlist only, through a request form.

## What a result cannot tell you

Google's documentation is direct about limits. Detection models "can produce false positives (flagging human art or photography as synthetic) and false negatives". A low score, or no Content Credentials, "doesn't guarantee that human creators made the content". Credentials are easily lost when a file is re-encoded, screenshotted or uploaded to a platform that strips metadata. They record who signed a file and what that signer asserted, not whether the scene happened, and camera makers such as Sony, Leica and Nikon sign real photos too.

The SynthID side has its own boundary. As our earlier reports on [Gemini's first image check](https://uncanny.news/stories/gemini-synthid-image-verification-2025/) and the [SynthID partner deals](https://uncanny.news/stories/synthid-partners-openai-kakao-elevenlabs/) explained, a watermark check can only find marks that a participating tool added. A face or voice from any other generator passes without a flag, so a clean result is not evidence that a person is real.

## Sources

- [Google: New updates to SynthID Detector](https://blog.google/innovation-and-ai/technology/ai/new-updates-to-synthid-detector/), 10 December 2026
- [Google Cloud: Detect AI-generated content with Verify AI](https://docs.cloud.google.com/gemini/platform/models/safety/verify-ai), last updated 11 December 2026
- [Google: Google expands SynthID Detector for AI content](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/synth-id-ai-content/), 7 October 2026, updated 29 October 2026
- [9to5Google: Google's SynthID AI content detector expands globally, will work on Apple's models 'soon'](https://9to5google.com/2026/10/07/google-synthid-ai-image-detector-launches-globally/), 7 October 2026
- [Google: 100 things we announced at I/O 2026](https://blog.google/innovation-and-ai/technology/ai/google-io-2026-all-our-announcements/), 20 May 2026
- [Google: SynthID Detector, a new portal to help identify AI-generated content](https://blog.google/innovation-and-ai/products/google-synthid-ai-content-detector/), 20 May 2025

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
