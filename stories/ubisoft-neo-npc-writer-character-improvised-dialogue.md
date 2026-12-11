# Ubisoft gave its experimental speaking characters a writer and an improvising model

Ubisoft's NEO NPC prototype paired a narrative director's character work with a language model, tuned by a data scientist to stay in character.

Ubisoft's experimental talking game characters were written by a person before a language model ever spoke for them. In an [article dated 19 March 2024](https://news.ubisoft.com/es-es/article/5qXdxhshJBXoanFZApdG3L/how-ubisofts-new-generative-ai-prototype-changes-the-narrative-for-npcs), the company describes NEO NPC, a prototype from a small research and development team at its Paris studio, built with Inworld's large language model and Nvidia's Audio2Face application. The team presented it at GDC 2024.

## Two people behind one character

Narrative director Virginie Mosser writes each character's backstory, hopes, formative experiences, personality and conversation style. Where she once used that material to guide her own dialogue writing, she now uses it to shape the model, and she keeps adjusting the character once the model starts improvising lines.

Data scientist Mélanie Lopez Malet works on keeping the model faithful to that creation. [According to Ubisoft](https://news.ubisoft.com/es-es/article/5qXdxhshJBXoanFZApdG3L/how-ubisofts-new-generative-ai-prototype-changes-the-narrative-for-npcs), she does this through guardrail systems, analysis of player input, the 3D environment and textual instructions.

Why that work is needed: a basic language model, in her description, produces boring and robotic answers, because it predicts words that commonly appear together. Conditioning it on the writer's backstory, personality and dialogue style moves it toward a specific character. Their check: while talking to a character, they ask "is this Lisa? Would Lisa say this?" If the answer is no, they look for what made the model stray.

## Limits built in

Filters catch toxic and inappropriate input, and the team separates a player antagonising a character from a player insulting it. Once toxicity is detected, the character stops cooperating. Mosser stresses that the characters do not have free will: they play a role in a story with a narrative arc.

Malet recounts one bias the team had to correct. A physically attractive female character gave answers that drifted toward the flirtatious, and the team reprogrammed it.

## What a player heard

WIRED reporter Megan Farokhmanesh [tried the demo at GDC](https://www.wired.com/story/artificial-intelligence-ai-non-player-characters-npcs-future/), talking into a microphone with Bloom, a character the demo paired with goals such as learning about the resistance. Her account is an independent look at the dialogue, separate from Ubisoft's own. To her ear his voice had a thin, machine-like quality without becoming unpleasant, and the exchange still felt uncanny and wooden. Malet told her the team added goals because early testers were shy about approaching characters. The reporter also probed another character's guardrails by being rude, which Malet called normal player behaviour.

## What this is, and is not

NEO NPC is described as a prototype, with work still needed before it could appear in a game. Ubisoft's article is a company account of the process. It reports no player study or measure of how convincing the characters were, and WIRED's account is one reporter's impression. [WIRED noted](https://www.wired.com/story/artificial-intelligence-ai-non-player-characters-npcs-future/) the demos were not yet playable by the public.

## Sources

- [Ubisoft News: How Ubisoft's New Generative AI Prototype Changes the Narrative for NPCs](https://news.ubisoft.com/es-es/article/5qXdxhshJBXoanFZApdG3L/how-ubisofts-new-generative-ai-prototype-changes-the-narrative-for-npcs), 19 March 2024
- [WIRED: Is AI the Future of NPCs?](https://www.wired.com/story/artificial-intelligence-ai-non-player-characters-npcs-future/), 26 March 2024

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
