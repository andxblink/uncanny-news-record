# People who used a deepfake checker shared fewer fakes when they could see others' reports

In a Japanese test, people were less likely to share a deepfake when they used a checker than when they did not, but only if they could see others' reports.

People in a Japanese experiment watched videos on a test social network and decided whether to pass them on. Those who ran a deepfake video through a built-in checker were less likely to share it, but only in the group that could also see how many other users had reported the video as suspicious. Among people who had the checker's answer alone, using it made no clear difference.

The result comes from a [one-page conference paper in Japanese](https://www.jstage.jst.go.jp/article/pacjpa/90/0/90_1096/_article/-char/ja/), put online on 28 December 2026. The PDF lists its authors at the Institute of Science Tokyo, the National Institute of Informatics and Nagoya University. Translations here are ours.

## How the test worked

The network, called XFinch, looks and works much like X. Participants were connected to each other in real time. A detection program told them whether a video was likely or unlikely to have been manipulated. They could watch, share or report videos.

A survey company recruited 1,312 Japanese participants. [The paper](https://www.jstage.jst.go.jp/article/pacjpa/90/0/90_1096/_pdf/-char/ja) analyses 527 of them, assigned at random to two groups: 245 could see only the checker's result, and 282 could also see the number of reports. The researchers did not invent those numbers. They were live counts of what other users in the same group had reported.

## What people shared

In the group that saw reports, the estimated chance of sharing a deepfake video was 25.7% when people used the checker and 49.8% when they did not. That is a gap of 24.1 percentage points. The authors call it statistically significant, meaning that chance alone would rarely produce a gap this large.

In the group without reports, the difference was not significant. The text gives no percentages for that group. The paper's chart puts both at roughly 40%.

Real videos show the opposite pattern in the chart: sharing was higher when the checker was used, at roughly 64% against 48% without reports and 57% against 49% with them. Those are our approximate readings, and the paper's text neither gives sharing figures for real videos nor discusses them.

The authors describe the drop in deepfake sharing as an effect of the tool, one that appears when it is combined with shared reports. But these figures do not prove that the checker caused it. The groups were formed at random, but the paper does not say that checking was. It describes people as able to use the tool and says they differed in how often they did. Yet its method section also says participants checked each video with the tool before answering, which sits oddly with a comparison of use and non-use. People who are wary of deepfakes may check more and also pass on fewer fakes, with or without the tool. The authors adjusted for each person's average use, which may not remove that problem.

## The checker makes mistakes

The study used 100 real videos and 100 deepfakes from public collections. The paper puts the checker's accuracy at 93.75% for the real videos and 74% for the deepfakes. So it got about one deepfake in four wrong. The paper does not explain how it measured this.

Nor does it report what people did after a wrong answer. A real video flagged by mistake could be held back, and a missed deepfake could look safe. Other research has found that [detectors can be fooled on purpose](https://uncanny.news/stories/deepfake-detectors-adversarial-attacks-query-budget/).

## What the authors conclude

They suggest that the result may reflect a social motive: people adjust what they do to the community around them. For networks that add a detection tool, they consider it important to show users' shared judgments too, in the style of Community Notes, where users add context to posts.

## What is not known

This is a single source, and a short one. It appears in the proceedings of the Japanese Psychological Association's meeting of 4 to 6 September 2026. J-STAGE, the platform that hosts it, [labels the proceedings series as peer reviewed](https://www.jstage.jst.go.jp/browse/pacjpa/-char/en). This paper's own page and text do not mention peer review, and we do not know what any review covered. The paper does not explain why the other 785 recruits are missing from this analysis.

It also does not say how long the effect lasts, whether it holds outside Japan, or what would happen on a real network. We found talks about XFinch by the same team, but no earlier paper that explains the method.

## Sources

- [Chen et al., Proceedings of the Annual Convention of the Japanese Psychological Association: Effects of Social Corrective Information on Mitigating Deepfake Spread](https://www.jstage.jst.go.jp/article/pacjpa/90/0/90_1096/_article/-char/ja/), 28 December 2026, in Japanese
- [The same paper as a PDF](https://www.jstage.jst.go.jp/article/pacjpa/90/0/90_1096/_pdf/-char/ja), in Japanese
- [J-STAGE: overview page of the proceedings series](https://www.jstage.jst.go.jp/browse/pacjpa/-char/en)

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
