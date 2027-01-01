# TaamToom gives chatbots a face that reacts as the reply arrives

TaamToom says its characters can nod when you pause mid-message, move their mouths to a chatbot’s voice and take a cue from the words in its reply.

TaamToom [released a software package on 1 January](https://security.snyk.io/package/npm/taamtoom) that lets developers put an animated face beside a chatbot’s replies. The character can appear to listen before you’ve even sent a message. In [one example in TaamToom’s instructions](https://taamtoom.com/docs), the chat sends the character a signal with each keystroke. Pause to think of the next word and the character is supposed to nod.

[Snyk’s version history](https://security.snyk.io/package/npm/taamtoom) lists both 0.1.0 and 0.1.1 for that day on npm, a directory of software for developers. TaamToom’s [terms of service](https://taamtoom.com/terms) carry an earlier effective date of 28 December 2026. Neither date tells us when the website first went live.

The [character catalogue](https://taamtoom.com/collection) includes a person called Mira, an octopus called Varu and a robot called Wouwou. The site using the face supplies the [AI that writes the answers](https://github.com/vikasipar/taamtoom).

The new package connects the face to the chat in React, a tool for building web pages. The [React component](https://github.com/vikasipar/taamtoom/blob/5c303d91dd468baf9448dd00cbb57344aa4bbf14/packages/taamtoom/src/index.tsx) passes changes in the chat’s status and messages to the character. By default, the component loads a separate script from taamtoom.com to draw the face.

## What makes a face look busy?

Suppose you ask a shop where your parcel is. If the face gets [only the text of the reply](https://taamtoom.com/docs), TaamToom says it looks thoughtful while it waits, then appears to speak as the words arrive. At the end, the software looks for particular words in the answer to pick an expression.

To show a search in progress, the shop can also [tell the character when the chatbot starts looking up orders](https://taamtoom.com/docs). Or the developer can give the face a direct instruction to look as though it’s searching. The expression alone gives the shopper no proof that the shop has checked the order.

Even a look of regret can come down to [how a request ended](https://taamtoom.com/docs). TaamToom says a failed request prompts a sorry face. If you stop the same request yourself, the character skips the apology.

## What moves the mouth?

For a [voice call in a web browser](https://taamtoom.com/docs), TaamToom says the character moves its mouth to the sound of the chatbot’s voice and goes back to listening when the sound stops. The developer can also supply a transcript so the character can react to the words.

In [TaamToom’s example for a mobile app](https://taamtoom.com/docs), the character sits in a small web page inside the app. The app sends the character a signal when the chatbot’s audio starts. The audio itself never reaches the character. TaamToom says the mouth then moves in a speaking rhythm without matching individual words. When the chatbot’s audio stops, the app sends a second signal to make the character look as though it’s listening. Neither signal tells the character whether a person is speaking.

These are TaamToom’s descriptions. Uncanny did not run the software or measure how closely the mouth follows speech. The examples leave open whether the face makes people more likely to trust an answer.

## Sources

- [Snyk: taamtoom](https://security.snyk.io/package/npm/taamtoom), package versions dated 1 January 2027
- [TaamToom: Add an animated avatar to your AI agent](https://taamtoom.com/docs), accessed 1 January 2027
- [TaamToom: Terms of service](https://taamtoom.com/terms), effective 28 December 2026
- [TaamToom: Animated characters for AI agents and chatbots](https://taamtoom.com/collection), accessed 1 January 2027
- [TaamToom on GitHub: Animated avatars for AI agents and chatbots](https://github.com/vikasipar/taamtoom), accessed 1 January 2027
- [GitHub: TaamToom React source, index.tsx](https://github.com/vikasipar/taamtoom/blob/5c303d91dd468baf9448dd00cbb57344aa4bbf14/packages/taamtoom/src/index.tsx), 1 January 2027

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
