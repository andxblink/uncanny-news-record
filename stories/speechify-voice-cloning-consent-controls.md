# Speechify now asks the speaker to read a phrase aloud before it clones a voice

Speechify now requires a recorded consent phrase to clone a voice and took cloning out of its consumer app. It says the check can be fooled.

The text-to-speech company Speechify now requires proof that a person agreed before it will copy their voice. A developer must have the speaker read a phrase that Speechify issues, record it and send that recording with the request. The company has also removed voice cloning from its flagship consumer app. [Axios reported the changes on 17 December 2026](https://www.axios.com/2026/12/17/speechify-senate-ai-voice-scams-probe), citing a congressional committee report shared with the outlet. According to Axios, Speechify made the changes during an inquiry into voice cloning companies that Senator Maggie Hassan, the ranking member of the Joint Economic Committee, began in April.

## How the new check works

Voice cloning makes a synthetic voice from recordings of a real person, so that software can say new things in that person's voice. Speechify's [developer changelog of 13 August 2026](https://docs.speechify.ai/build/changelog/2026/8/13) says that creating a cloned voice "now requires proof that the speaker agreed to it", in place of the consent field developers used to send. The developer first asks Speechify for a challenge, giving the speaker's full name, and gets back a phrase. The speaker reads that phrase aloud and is recorded. Speechify then "transcribes the recording, checks it against the phrase it issued, and keeps it as the consent record for that voice". Each phrase works only once, only in the developer's own workspace, and expires after a short time.

The company first ran the new check alongside the old one. A [changelog entry of 23 September 2026](https://docs.speechify.ai/build/changelog/2026/9/23) says the old consent field is now "switched off, on every API version". A request without the recorded phrase is refused with an error. Voices cloned before the change keep working. Speechify explains why it gave developers less than its usual year to adapt: "An endpoint that clones a voice without checking the speaker agreed is a safety liability rather than an old request shape."

## What came before

In tests published by [Consumer Reports](https://innovation.consumerreports.org/AI-Voice-Cloning-Report-.pdf), which Axios dates to March 2025, Speechify was one of four companies that "required only that we check a box confirming that we had the legal right to clone the voice". The testers could make clones from publicly available audio. Two other companies made misuse harder, one of them by having the user read and record a consent statement, a method like the one Speechify now uses.

Axios lists further changes Speechify made during the inquiry. Cloning is now limited to paying customers of Speechify's developer tools. Requests are screened to block copies of the voices of more than 1,600 public officials worldwide. The company has also released a free tool that lets anyone check whether a recording was made with Speechify.

## The limits

Speechify told the committee that "no single safeguard is complete", Axios reports, citing a footnote in the report: someone could fool the new check with a voice clone made by another provider. Consumer Reports described the same weakness in its report: a clone made on a second platform could be used to read the consent statement required by the first.

The details from the committee report here are as Axios reported them. Axios also says the report does not show whether ElevenLabs or VEED, two other companies in the inquiry, made similar changes.

## Sources

- [Axios: Exclusive: AI voice cloning giant tightens safeguards after congressional probe](https://www.axios.com/2026/12/17/speechify-senate-ai-voice-scams-probe), 17 December 2026
- [Speechify AI API: API: voice cloning now verifies the speaker's consent](https://docs.speechify.ai/build/changelog/2026/8/13), 13 August 2026
- [Speechify AI API: API: voice cloning requires verified consent on every API version](https://docs.speechify.ai/build/changelog/2026/9/23), 23 September 2026
- [Consumer Reports: AI Voice Cloning: Do These 6 Companies Do Enough to Prevent Misuse?](https://innovation.consumerreports.org/AI-Voice-Cloning-Report-.pdf), March 2025

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
