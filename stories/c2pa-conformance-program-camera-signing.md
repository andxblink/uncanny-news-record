# What C2PA certification checks when a camera signs a photograph

The C2PA Conformance Program tests whether devices and software create, sign and read Content Credentials correctly. It does not vouch for who is pictured.

The Coalition for Content Provenance and Authenticity (C2PA) has a formal program that tests whether devices and software implement its Content Credentials standard correctly. In a [blog post dated 9 October 2025](https://contentauthenticity.org/blog/raising-the-bar-for-trust-introducing-the-c2pa-conformance-program), Andy Parsons of the Content Authenticity Initiative (CAI) wrote that the C2PA Conformance Program was soft-launched in June and is "now fully up and running, accepting submissions."

## What the program tests

Content Credentials are records, called manifests, that are attached to a file and signed. The program, [according to the CAI](https://contentauthenticity.org/blog/raising-the-bar-for-trust-introducing-the-c2pa-conformance-program), checks that an implementation "correctly creates, signs, and reads C2PA manifests," and that it protects them with cryptographic and certificate validation.

Put simply, it checks the machinery. Does a camera, phone or piece of software write the record in the right format? Does it sign it and protect it with the required cryptography and certificates? Can it read records made by others?

## Two levels, and a first device

At launch, the program introduced two security levels, the higher of them covering capture and signing.

The post also made a claim about one phone. According to the CAI, Google's Pixel 10 had reached the higher conformance level, the first device to meet its requirements for capture and signing. That is the CAI's statement as of October 2025, about the levels available then.

## What certification does not cover

For questions about real and synthetic people, the boundaries of this program matter. Conformance is about whether an implementation handles Content Credentials correctly. It is a test of the device or software, not of any particular photograph.

A conformant camera signing a picture speaks to the record and the implementation that produced it. It does not say who the person in the picture is. It does not check whether a caption tells the truth. And it does not tell a viewer whether the person photographed agreed to be photographed or to have the image shared.

Those are questions a viewer might ask of a portrait when wondering whether it is real. Certification strengthens one link in the chain: confidence that the record attached to an image was made and signed by a tested implementation. The rest still depends on context, reporting and judgement.

## Why it matters

A tested baseline gives anyone reading Content Credentials more reason to trust how they were made. It also makes clearer what such a record can carry, and what it cannot.

## Sources

- [Content Authenticity Initiative: Raising the bar for trust: introducing the C2PA Conformance Program](https://contentauthenticity.org/blog/raising-the-bar-for-trust-introducing-the-c2pa-conformance-program), 9 October 2025

*Correction, 28 November 2026. An earlier version said people often ask these questions.*

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
