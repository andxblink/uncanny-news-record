# A French lip-sync add-on for Unity gives two sounds in ‘montagne’ one mouth shape

An unofficial LipSync Pro add-on assigns rounded lips to the French consonant written ‘gn’ because it shares a dictionary symbol with a vowel.

An [unofficial French add-on for LipSync Pro in Unity](https://github.com/jopango/LipSyncPro-French-Unity/blob/9f70f159cdc46fe1fd3b7c2bc01a82735c94c230/README.md) tells an animated character to round its lips twice in *montagne*. The first time is for the vowel written *on*, as in *bon*. The second is for the consonant written *gn*, a mismatch the developer flags in the project notes.

The GitHub user jopango [posted the files on 1 January](https://github.com/jopango/LipSyncPro-French-Unity/commit/9f70f159cdc46fe1fd3b7c2bc01a82735c94c230). To turn French dialogue into instructions for a character’s mouth, the add-on relies on a pronunciation dictionary [updated in 2014](https://github.com/prosodylab/prosodylab.dictionaries/commit/dbef17597a0132b3a1851778a3ecf97934723dbc).

## One word shows both uses

Take the entry for *montagne* in the [French dictionary from Prosodylab](https://raw.githubusercontent.com/prosodylab/prosodylab.dictionaries/dbef17597a0132b3a1851778a3ecf97934723dbc/fr.dict). The line reads “MONTAGNE m N t a N”. To the right of the word are the sounds in the order the character needs to say them. The first capital N stands for the vowel in *mon*. The last one stands for *gn*. The same symbol turns up in the shorter entry “BON b N”.

The difference between N and n matters here. The [file that pairs sounds with mouth shapes](https://github.com/jopango/LipSyncPro-French-Unity/blob/9f70f159cdc46fe1fd3b7c2bc01a82735c94c230/Assets/Rogo%20Digital/LipSync%20Pro/AutoSync/Phoneme%20Maps/ProsodyLabFR-PrestonBlair.asset) gives a lowercase n the same setting as d and t. A capital N gets a different setting called U. There’s only one entry for capital N, with no way in that row to choose a shape based on where the sound falls in a word.

The [instructions](https://github.com/jopango/LipSyncPro-French-Unity/blob/9f70f159cdc46fe1fd3b7c2bc01a82735c94c230/README.md) say an animator can edit the pairings in Unity. Suppose an animator wanted to take the rounding out of *gn*. Changing that one row would also change the mouth shape for the vowel earlier in *montagne* and the one in *bon*.

## Timing is a separate question

According to the [setup guide](https://github.com/jopango/LipSyncPro-French-Unity/blob/9f70f159cdc46fe1fd3b7c2bc01a82735c94c230/README.md), the animator supplies a recording and an exact transcript. LipSync Pro’s AutoSync feature uses a tool called Montreal Forced Aligner to mark when the sounds occur. Even if every mark fell at just the right moment, the same rule would still tell the character to round its lips for *gn*.

The [project](https://github.com/jopango/LipSyncPro-French-Unity/blob/9f70f159cdc46fe1fd3b7c2bc01a82735c94c230/README.md) requires a character set up with a collection of mouth shapes called Preston Blair. Animators need to install the alignment tool separately. They also have to get the French speech model and pronunciation dictionary from other projects. The developer credits Anthropic’s Claude with generating the settings and the documentation.

The [project notes](https://github.com/jopango/LipSyncPro-French-Unity/blob/9f70f159cdc46fe1fd3b7c2bc01a82735c94c230/README.md) give no accuracy figures and report no viewer test. It’s still unclear whether anyone watching the character speak would notice that second rounding.

## Sources

- [jopango: French AutoSync for LipSync Pro](https://github.com/jopango/LipSyncPro-French-Unity/blob/9f70f159cdc46fe1fd3b7c2bc01a82735c94c230/README.md), 1 January 2027
- [jopango: Original GitHub commit](https://github.com/jopango/LipSyncPro-French-Unity/commit/9f70f159cdc46fe1fd3b7c2bc01a82735c94c230), 1 January 2027
- [Prosodylab: French pronunciation dictionary](https://raw.githubusercontent.com/prosodylab/prosodylab.dictionaries/dbef17597a0132b3a1851778a3ecf97934723dbc/fr.dict), 13 May 2014
- [Prosodylab: GitHub commit updating the French dictionary](https://github.com/prosodylab/prosodylab.dictionaries/commit/dbef17597a0132b3a1851778a3ecf97934723dbc), 13 May 2014
- [jopango: ProsodyLabFR-PrestonBlair.asset](https://github.com/jopango/LipSyncPro-French-Unity/blob/9f70f159cdc46fe1fd3b7c2bc01a82735c94c230/Assets/Rogo%20Digital/LipSync%20Pro/AutoSync/Phoneme%20Maps/ProsodyLabFR-PrestonBlair.asset), 1 January 2027

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
