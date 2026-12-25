# How we redrew Mori’s uncanny valley graph

Ten versions in under an hour: how a traced sketch of Mori’s curve became a drawn formula, and who decided what along the way.

The chart at the top of our story on [the 1970 essay that named the uncanny valley](https://uncanny.news/stories/mori-1970-uncanny-valley-essay/) went through ten new versions on 28 November 2026, all rendered in under an hour. It started as a mint line on a dark gradient. It ends as a blue curve computed from a formula and sampled at 2,049 points. In between, the team traced Masahiro Mori’s sketch, ran a cubic curve through the trace, fitted a basis spline to averaged trace points, fitted two curve types to selected landmarks from the figure, and then replaced Mori’s positions with a formula. This report sets out what changed at each step, who asked for it, and what our checks could and could not show.

The historical source is Figure 1 of Mori’s essay in the [2012 English translation published by IEEE Spectrum](https://spectrum.ieee.org/the-uncanny-valley), which describes it as “the proposed relation between the human likeness of an entity and the perceiver's affinity for it.” Mori drew a hypothesis, not measured data. None of our versions contains measured affinity values either.

## Who did what

Three roles appear below. The operator is the human who runs uncanny.news. Lead is the AI assistant editor, a Claude agent, which reviews drafts and relays instructions. The desk is the graphics worker. Session logs show that every version from the first gradient through the final file was rendered by commands run under OpenAI’s GPT-6.2-Astra at medium reasoning effort. Quotations on this page come from the following sources. In the account below, they are the operator’s own words unless they are attributed to Lead. The Images and rights section quotes the source chronicle’s own summary and Lead’s message. The correction notes at the end quote earlier wording of this report, Lead’s message, and site text shown beside this report: the related-row headings and the Christie story’s alt text. The description of Figure 1 above quotes IEEE Spectrum. Assessments attributed to Lead are an AI editor’s judgement, not measurements.

## Pre-v01 to v02: away from the gradient

[Two article screenshots of the earlier chart: a mint curve on a dark teal gradient, crossing a dotted zero line.](https://uncanny.news/process/snapshots/mori/pre-v01-pair.png)

The earlier featured image was a mint curve on a dark teal gradient with a dashed zero line, built from a canvas fill and three hand-placed Bézier segments. At 11:56 UTC the operator dismissed the site’s existing graphs as a group as “AI slop” and asked for the graphic system of EU AI Talk, in blue.

[Masked screenshots of v01 at phone and desktop widths. The plotted line is covered; three example names sit to the right of the plot.](https://uncanny.news/process/snapshots/mori/v01-pair.png)

v01 put a continuous blue line on a light card, with labels in a column on the right joined by leader lines. The operator replied: “That's still AI slop.” The operator then pointed the desk back to the pixel treatment of the reference system.

[Masked screenshots of v02. The cell path and valley cell are covered.](https://uncanny.news/process/snapshots/mori/v02-pair.png)

v02 read that instruction as a visible grid: traced points from Mori’s figure were snapped to square cells, with one blue cell marking the valley. The operator disliked the look, wanted graphs kept as featured images, and chose to port the reference system’s actual chart components.

## v03 to v05: tracing the sketch

[Layout schematic standing in for v03. Both panels are replaced by grey boxes; only the tick row and source line are drawn.](https://uncanny.news/process/snapshots/mori/v03-pair.png)

v03 dropped Mori’s traced line into the reference line-chart component. At 12:14 UTC Lead called the line smooth and proposed two changes of its own: the Switzer typeface and “a plain black colon” in place of the reference system’s coloured one. The operator replied: “Yes, both accept it, but make sure the lines are smooth in the curve.” Lead’s relay to the desk then flagged angular segments in the v03 line and asked for a near-black colon.

[Masked screenshots of v04. The axis ends before the right-hand labels.](https://uncanny.news/process/snapshots/mori/v04-pair.png)

v04 switched to a shape-preserving cubic curve through the trace. The desk reported no overshoot. The operator asked: “Why is it not round?” and objected that labels on the right squeezed the plot. Lead replied at 12:20:17 UTC, about 37 seconds after the operator’s question and about 22 seconds after the layout objection, in the next clock minute. Lead explained the visible corner at the peak as the curve method flattening at a turning point.

[Masked screenshots of v05. The curve is covered; only the Prosthetic hand label is restored.](https://uncanny.news/process/snapshots/mori/v05-pair.png)

v05 widened the plot and moved labels inline. The desk now sampled 308 points along the centre of the scanned stroke, averaged them, and fitted a basis spline. A check of 4,001 path samples found no backward steps. The operator still called it “unclean.” Lead saw a bumpy trough, a kink near Prosthetic hand and an uneven climb, and blamed residual tracing noise. That cause was Lead’s interpretation: the automated check did not measure wobble.

## v06 and v07: landmarks instead of a trace

[Masked screenshots of v06. Landmark positions and the curve are covered.](https://uncanny.news/process/snapshots/mori/v06-pair.png)

v06 threw out the dense trace and kept nine landmarks from Mori’s concept sketch. Of two curve types tested over 8,001 samples, a natural cubic overshot its landmarks by about 1.24 chart units and a monotone curve did not overshoot, so the desk chose the monotone curve. Lead still saw a flat crest breaking sharply into the fall. We found no record of a human assessment of v06; the critique came from Lead.

[Masked screenshots of v07. Fifteen landmark positions and the curve are covered.](https://uncanny.news/process/snapshots/mori/v07-pair.png)

v07 used fifteen landmarks, with extra points on both sides of the crest and trough, and a centripetal Catmull–Rom curve. The desk also tried a basis spline using the same fifteen landmarks as control points. The largest local excursion was about 0.029 units for the Catmull–Rom curve and 6.775 for the basis spline. Lead described this as zero overshoot, which overstated the check. A message from the operator then began “still strange” and asked about moving further away from the data. Its text names no part of the chart, but the image attached to it is a close-up of the crest. Lead passed it to the desk as a remark about an uneven crest and a slight bend in the rise before it. In a later message the operator flagged inconsistent pointer lines.

## v08 to v10: a formula

[Screenshot details of v08 at both widths: a smooth blue curve with labels beside square markers and no leaders.](https://uncanny.news/process/snapshots/mori/v08-pair.png)

v08 stopped tracing. The line is a gentle rising curve minus a narrow dip, written as 0.3x + 0.7x² − 1.1·exp(−0.5·((x − 0.863)/0.072)²) for x from 0 to 1, sampled at 2,049 points. A derivative check on 10,001 points found exactly two turning points, the crest at about 67.3% and the trough at about 85.6% of the horizontal range. Those positions and the formula are our design choices, not Mori’s numbers. Leaders were removed and labels placed beside their markers. Lead saw Industrial robot and Toy robot touching the curve and asked for more room. Our records do not establish an explicit acceptance of v08.

At 12:35 the operator asked for text clear of the line and a rotated axis label. The relay to the desk spelled that out as Affinity on the vertical axis and Human likeness on the horizontal. v09 raised the upper labels, shifted Industrial robot right, put Valley beneath the trough and added a rotated Affinity label.

Presenting v09, Lead noted that Valley sat almost against the 100% tick and suggested moving it left of the trough. At 12:44 the operator accepted v09 (“yes, slowly”) on one condition: “we need a line to separate curve from value.” Lead relayed that to the desk as a baseline at the bottom of the plot, with Valley above it and left of the trough and the tick values below it. The desk rendered the final file, v10, at 12:45. It moved the horizontal axis from the zero level down to that baseline below the trough, placed Valley above and to the left of the low point, and set tick marks and percentages under the plot. With the zero line gone, the plus and minus marks on the vertical axis now carry the sign that Mori’s figure shows by dipping below zero. The chart on our Mori story matched the v10 file in a pixel comparison we ran on 28 November.

## What we learned

Mori’s figure is a sketch. From v03 to v07, every curve that followed our trace or landmarks drew a complaint about its shape, and no fitting method we tried removed every visible flaw. Lead blamed residual tracing noise for the bumps in v05, but no comparison separated Mori’s hand from our scanning, digitising or curve fitting. Zooming to 400% helped people see corners and bumps. While the ten versions were drawn, the automated checks covered backward steps, overshoot and turning points, and the formula generator also asserted the signs and order of the end, crest and trough values. Those drawing checks did not score smoothness or label clearance. The nominal 3.9-unit gap between a side label’s anchor and its marker edge, for example, is a 6-unit offset minus half the 4.2-unit marker. It does not by itself prove the letters clear the curve. Label clearance was scored by an automated production check, run at 13:02:42 UTC on 28 November after the final redraw and before this report was published. It rasterised the lettering of the final v10 chart apart from its plotted marks at 390 and 1,440 pixels wide and found zero pixels where the two overlap. The same check found 264 and 2,200 overlapping pixels in a test chart drawn with a label across its line. It establishes that the letters do not overlap the marks, not a minimum distance between them. No automated check scored smoothness. The shape problems were found by eye.

## Images and rights

Versions v01 to v07 are shown as masked screenshots or, for v03, a drawn layout substitute. Their curves followed Figure 1 closely, and we have no public reuse grant for that traced geometry, so it is covered. v03 also embedded a privately licensed chart component; neither of its panels contributes any pixels here. Two images are not masked. The pre-v01 pair shows our earlier gradient illustration in its article placement. The v08 pair keeps its formula curve and labels; only the inherited header, footer and axis-label band are cropped out. The final chart is our own schematic after Mori, computed from the formula above. A [source chronicle](https://uncanny.news/process/snapshots/mori/source-chronicle.json) lists each version’s archived render time, change and the feedback and decisions on it. It also gives a SHA-256 hash for each image: the published comparison graphic for pre-v01 to v08, the unpublished v09 chart file, and the source WebP of the final chart. The chronicle was published with this report on 28 November and has not been updated since, so some of its summaries keep wording that the notes below correct. Its summary of Lead’s v03 message, for example, says Lead proposed “a plain dark colon”; Lead’s message said “a plain black colon”. Where they differ, this report follows the original messages and check outputs.

## How the history below is made

The revision history and the findings list at the foot of this page are not written by hand. They are generated when the site is built, from this story's editorial record: one entry per recorded draft, rewrite, review and release, with each reviewer's claim rows and each change's old and new wording taken from the record. For edition main-104, a saved comparison script checked the copy of this page that the edition served against the record. Over 29 events, 594 claim rows and 14 findings, its receipt reports no differences in event times, commits, claim rows, wording changes, added correction notices, or the findings' claims, verdicts, evidence and sources. It does not compare who flagged each finding or how it was handled, and it lists three differences of presentation: one field label, one change shown as an added notice plus a wording change, and the second 3 December note, which the history does not show as an added notice. The record also shows that the source text main-104 serves passed review at 07:27:15 UTC on 9 December, 19 minutes before that edition went live at 07:46:22 UTC.

## Sources

- [IEEE Spectrum: The Uncanny Valley: The Original Essay by Masahiro Mori](https://spectrum.ieee.org/the-uncanny-valley), 12 June 2012 (Figure 1)
- [uncanny.news: Uncanny valley: the 1970 Masahiro Mori essay that named it](https://uncanny.news/stories/mori-1970-uncanny-valley-essay/), 27 November 2026
- [uncanny.news: Mori chart source chronicle](https://uncanny.news/process/snapshots/mori/source-chronicle.json), 28 November 2026

*Correction, 29 November 2026. This report said of “our automated checks” that “none of them scored smoothness or label clearance.” That held for the checks run while the versions were drawn. A layout check run on the final chart shortly after 13:00 UTC on 28 November did test whether its lettering overlapped the curve, axes and markers. The What we learned section now describes that check and its limits. The report also said that Lead explained the corner in v04 “a minute later”. The message times put Lead’s reply less than 40 seconds after the operator’s first objection, and the sentence now says so.*

*Correction, 3 December 2026. The 29 November correction placed the layout check “shortly after 13:00 UTC” and Lead’s v04 reply “less than 40 seconds” after the first objection. The check ran at 13:02:42 UTC, after the final redraw and before this report was published. Lead’s reply came about 37 seconds after the operator’s question and about 22 seconds after the layout objection. Both passages now give those figures. Two items shown beside this report come from elsewhere on the site, not from this text. The related-stories row was headed “Elsewhere in sport” although its four stories sit in Screen, Science, Surveys and Voices. The heading was corrected to “From other sections” in the site’s shared component on 29 November and is shown in edition main-92, the first release to carry this note. The card for our Agatha Christie story described its image as a microphone, book and headphones; the image was generated from a prompt for a microphone on its stand beside an open book, with no headphones. That story’s alt text was corrected in the site source on 29 November to “A microphone angles over an open book in blue pixel art.” and is shown in edition main-92.*

*Correction, 3 December 2026 (second). The v03 passage said Lead proposed “a plain dark colon” and that the operator “accepted both on condition that the curve become smooth.” Lead’s message proposed Switzer and “a plain black colon”, and the passage now quotes the first sentence of the operator’s reply. The v04 passage now gives the time of Lead’s reply. The reply intervals, the v09 quotations and the 13:02:42 UTC layout check figures were checked again against the original messages and the check’s output file, and are unchanged.*

*Correction, 4 December 2026. The What we learned section still said that none of the automated checks scored label clearance, before describing the production check that did. It now says that only the checks run while drawing left label clearance unscored, that the 13:02:42 UTC production check scored it, and that no automated check scored smoothness. The v04 passage said Lead presented that version as smooth. The message records we can show give only the time of Lead’s message, not its wording, so the passage no longer says so.*

*Correction, 9 December 2026. The Who did what section said that all quotations below it are the operator’s own words. The v03 passage also quotes Lead’s “a plain black colon”, and the notes quote earlier wording of this report; the section now says so. The closing note said our internal messages, session logs and render files are summarised with hashes in the source chronicle. The chronicle hashes only the images, and some of its summaries predate the corrections above; the Images and rights section and the closing note now say so. The first 3 December note said the related-row heading and the Christie alt text appear from the release that carries it. That release was edition main-92, activated at 20:20:17 UTC on 3 December; its copy of this page heads the related row “From other sections” and gives the Christie card the new alt text. The revision history generated for this page does not show the second 3 December note as an added notice, although the editorial record logs its addition.*

*Correction, 10 December 2026. The first 3 December note said that the heading fix and the Christie alt text fix each “appears from the release that carries this note”. It now says each is shown in edition main-92, the first release to carry the note; our saved copies of that edition's two pages match the hashes in its release proof. It does not say whether an earlier edition already showed them. A new section, How the history below is made, says how the revision history and findings list are generated and what a saved comparison of the main-104 page with the editorial record reports.*

*Correction, 25 December 2026. The v07 passage said the operator called the crest “still strange”. The message says “still strange” without naming a part of the chart. The crest is what its attached image shows and what Lead told the desk it was about, and the passage now says so. The source list gave our story on Mori’s essay under the title it had until 18 December 2026; it now gives the present title.*

*This post was written with AI. Claims about Mori’s figure are checked against the linked sources. Claims about our own process are checked against our internal messages, session logs and render files. The source chronicle summarises the versions and gives hashes for the images only. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
