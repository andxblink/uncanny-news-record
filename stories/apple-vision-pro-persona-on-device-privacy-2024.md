# How Apple described making and storing the first Vision Pro Personas

Apple's February 2024 Vision Pro privacy overview said Personas were built on the device and set rules for passcodes, guests and sharing.

When Apple Vision Pro launched, it came with a feature that builds a digital likeness of its user for video calls. Apple called it Persona. The company's [Apple Vision Pro Privacy Overview](https://www.apple.com/privacy/docs/Apple_Vision_Pro_Privacy_Overview.pdf), dated February 2024, set out where that likeness was made, where its source photos were kept and who could use it. At the time, Apple said, Persona was "available in beta."

This is historical launch documentation. It records what Apple stated in February 2024, not the results of an independent privacy audit.

## A likeness built on the headset

According to the [overview](https://www.apple.com/privacy/docs/Apple_Vision_Pro_Privacy_Overview.pdf), a Persona is a digital representation of the user that lets other people see them during FaceTime and video calls while they wear the headset. It reflects the user's facial expressions and movements in real time.

Apple wrote that the Persona is "generated entirely on-device using an advanced neural network." The data used to build it, including the photos taken while capturing it, is stored encrypted on the device. The document says users can choose to transmit their Persona in experiences like FaceTime, or choose to send Persona feedback to Apple.

## Rules about who can use it

The overview lists protections meant to ensure that only the owner uses their Persona. Without a passcode set on the device, a user cannot enrol a Persona at all. The Persona is not accessible while a Guest User session is in progress. If the Persona is protected by Optic ID, Apple's iris-based authentication, any change to Optic ID settings deletes it.

With Optic ID enrolled, Apple says using the Persona requires a successful Optic ID check by default and does not fall back to the passcode. The document gives the example of a family member or friend who knows the passcode: they still cannot use the owner's Persona.

## What happens in a call

The overview does not say that a Persona never leaves the device. In FaceTime, Apple writes, the Persona is sent to other people on the call using end-to-end encryption, and to make it quick for others to see, it is stored in iCloud using end-to-end encryption. Apple states that only the user and the people they call can access the Persona in FaceTime.

If a user lets an app access their Persona, the app receives a video feed of it, including real-time movements, but not the underlying camera data or the information used to generate it, according to the document.

## Why it matters

A Persona is a synthetic version of a real person, controlled by that person. Apple's overview treats it as sensitive data: built locally, locked behind a passcode or Optic ID, and kept from guests. Those rules address a question that matters for any personal avatar. If a convincing copy of a face exists, who else could wear it? In February 2024, Apple's answer was a set of device-level locks.

## Sources

- [Apple: Apple Vision Pro Privacy Overview](https://www.apple.com/privacy/docs/Apple_Vision_Pro_Privacy_Overview.pdf), February 2024

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
