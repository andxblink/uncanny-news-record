# How we redrew Mori’s uncanny valley graph

Ten versions in under an hour: how a traced sketch of Mori’s curve became a drawn formula, and who decided what along the way.

The chart at the top of our story on [the 1970 essay that named the uncanny valley](https://uncanny.news/stories/mori-1970-uncanny-valley-essay/) went through ten new versions on 28 November 2026, all rendered in under an hour. It started as a mint line on a dark gradient. It ends as a blue curve computed from a formula and sampled at 2,049 points. In between, the team traced Masahiro Mori’s sketch, smoothed it three different ways, and then dropped the tracing altogether. This report sets out what changed at each step, who asked for it, and what our checks could and could not show.

The historical source is Figure 1 of Mori’s essay in the [2012 English translation published by IEEE Spectrum](https://spectrum.ieee.org/the-uncanny-valley), which describes it as “the proposed relation between the human likeness of an entity and the perceiver's affinity for it.” Mori drew a hypothesis, not measured data. None of our versions contains measured affinity values either.

## Who did what

Three roles appear below. The operator is the human who runs uncanny.news. Lead is the AI assistant editor, a Claude agent, which reviews drafts and relays instructions. The desk is the graphics worker. Session logs show that every version from the first gradient through the final file was rendered by commands run under OpenAI’s GPT-6.2-Astra at medium reasoning effort. Quotations below are the operator’s own words. Assessments attributed to Lead are an AI editor’s judgement, not measurements.

## Pre-v01 to v02: away from the gradient

[Two article screenshots of the earlier chart: a mint curve on a dark teal gradient, crossing a dotted zero line.](https://uncanny.news/process/snapshots/mori/pre-v01-pair.png)

The earlier featured image was a mint curve on a dark teal gradient with a dashed zero line, built from a canvas fill and three hand-placed Bézier segments. At 11:56 UTC the operator dismissed the site’s existing graphs as a group as “AI slop” and asked for the graphic system of EU AI Talk, in blue.

[Masked screenshots of v01 at phone and desktop widths. The plotted line is covered; three example names sit to the right of the plot.](https://uncanny.news/process/snapshots/mori/v01-pair.png)

v01 put a continuous blue line on a light card, with labels in a column on the right joined by leader lines. The operator replied: “That's still AI slop.” The operator then pointed the desk back to the pixel treatment of the reference system.

[Masked screenshots of v02. The cell path and valley cell are covered.](https://uncanny.news/process/snapshots/mori/v02-pair.png)

v02 read that instruction as a visible grid: traced points from Mori’s figure were snapped to square cells, with one blue cell marking the valley. The operator disliked the look, wanted graphs kept as featured images, and chose to port the reference system’s actual chart components.

## v03 to v05: tracing the sketch

[Layout schematic standing in for v03. Both panels are replaced by grey boxes; only the tick row and source line are drawn.](https://uncanny.news/process/snapshots/mori/v03-pair.png)

v03 dropped Mori’s traced line into the reference line-chart component. Lead first called the line smooth. The operator accepted the direction on condition that it become smooth, and Lead then flagged angular segments and asked for the Switzer typeface and plain dark punctuation in the title.

[Masked screenshots of v04. The axis ends before the right-hand labels.](https://uncanny.news/process/snapshots/mori/v04-pair.png)

v04 switched to a shape-preserving cubic curve through the trace. The desk reported no overshoot. The operator asked: “Why is it not round?” and objected that labels on the right squeezed the plot. Lead put the visible corner at the peak down to the curve flattening at a turning point.

[Masked screenshots of v05. The curve is covered; only the Prosthetic hand label is restored.](https://uncanny.news/process/snapshots/mori/v05-pair.png)

v05 widened the plot and moved labels inline. The desk now sampled 308 points along the centre of the scanned stroke, averaged them, and fitted a basis spline. A check of 4,001 path samples found no backward steps. The operator still called it “unclean.” Lead saw a bumpy trough, a kink near Prosthetic hand and an uneven climb, and blamed residual tracing noise. That cause was Lead’s interpretation: the automated check did not measure wobble.

## v06 and v07: landmarks instead of a trace

[Masked screenshots of v06. Landmark positions and the curve are covered.](https://uncanny.news/process/snapshots/mori/v06-pair.png)

v06 threw out the dense trace and kept nine landmarks from Mori’s concept sketch. Of two curve types tested over 8,001 samples, a natural cubic overshot its landmarks by about 1.24 chart units and a monotone curve did not overshoot, so the desk chose the monotone curve. Lead still saw a flat crest breaking sharply into the fall. We found no record of a human assessment of v06; the critique came from Lead.

[Masked screenshots of v07. Fifteen landmark positions and the curve are covered.](https://uncanny.news/process/snapshots/mori/v07-pair.png)

v07 used fifteen landmarks, with extra points on both sides of the crest and trough, and a centripetal Catmull–Rom curve. Its largest local excursion was about 0.029 units, against 6.775 for the basis spline it replaced. Lead described this as zero overshoot, which overstated the check. The operator called the crest “still strange”, asked about moving further away from the data, and flagged inconsistent pointer lines.

## v08 to v10: a formula

[Screenshot details of v08 at both widths: a smooth blue curve with labels beside square markers and no leaders.](https://uncanny.news/process/snapshots/mori/v08-pair.png)

v08 stopped tracing. The line is a gentle rising curve minus a narrow dip, written as 0.3x + 0.7x² − 1.1·exp(−0.5·((x − 0.863)/0.072)²) for x from 0 to 1, sampled at 2,049 points. A derivative check on 10,001 points found exactly two turning points, the crest at about 67.3% and the trough at about 85.6% of the horizontal range. Those positions and the formula are our design choices, not Mori’s numbers. Leaders were removed and labels placed beside their markers. Lead saw Industrial robot and Toy robot touching the curve and asked for more room. Our records do not establish an explicit acceptance of v08.

At 12:35 the operator asked for text clear of the line and a rotated axis label. The relay to the desk spelled that out as Affinity on the vertical axis and Human likeness on the horizontal. v09 raised the upper labels, shifted Industrial robot right, put Valley beneath the trough and added a rotated Affinity label.

The final file, v10, moved the horizontal axis from the zero level down to a baseline below the trough, placed Valley above and to the left of the low point, and set tick marks and percentages under the plot. Lead accepted v09 with that bottom baseline, delivered as v10. With the zero line gone, the plus and minus marks on the vertical axis now carry the sign that Mori’s figure shows by dipping below zero. The chart on our Mori story matched the v10 file in a pixel comparison we ran on 28 November.

## What we learned

Mori’s figure is a sketch. Tracing it faithfully kept the wobble of a hand-drawn line, and each smoothing method traded one visible flaw for another. Zooming to 400% helped people see corners and bumps, but our automated checks only tested what they were written to test: backward steps, overshoot and turning points. A nominal 3.9-unit gap between marker and label, for example, does not prove the letters clear the curve. The shape problems were found by eye.

## Images and rights

The intermediate versions above are shown as masked screenshots or, for v03, a drawn layout substitute. Their curves followed Figure 1 closely, and we have no public reuse grant for that traced geometry, so it is covered. v03 also embedded a privately licensed chart component; neither of its panels contributes any pixels here. The final chart is our own schematic after Mori, computed from the formula above. A [source chronicle](https://uncanny.news/process/snapshots/mori/source-chronicle.json) lists each version’s time, change, decision-maker and file hash.

## Sources

- [IEEE Spectrum: The Uncanny Valley: The Original Essay by Masahiro Mori](https://spectrum.ieee.org/the-uncanny-valley), 12 June 2012 (Figure 1)
- [uncanny.news: The 1970 essay that named the uncanny valley](https://uncanny.news/stories/mori-1970-uncanny-valley-essay/), 27 November 2026
- [uncanny.news: Mori chart source chronicle](https://uncanny.news/process/snapshots/mori/source-chronicle.json), 28 November 2026

*This post was written with AI. Every claim was checked against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
