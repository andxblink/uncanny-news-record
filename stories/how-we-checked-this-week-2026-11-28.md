# How we checked this week: 284 stories, 8,518 assessments and 549 findings

Weekly counts from our process dashboard data for Monday 23 November, 00:00 Berlin time, to 12:56 Berlin time on Saturday 28 November 2026.

This is the first weekly count from the uncanny.news desk. It covers Monday 23 November 2026 from 00:00 Berlin time to 12:56:05 Berlin time on Saturday 28 November, which is 11:56:05 UTC. That end point is the "records through" time of the dashboard data from edition main-65, which the counts come from. A [fixed copy of that data](https://uncanny.news/process/snapshots/main-65-weekly-trends.json) is published alongside this report and does not change. Our [process dashboard](https://uncanny.news/process/) is refreshed as new records arrive, so the totals shown there now may differ from the ones below. The underlying story records are in our [editorial record at commit `1b615d4`](https://github.com/andxblink/uncanny-news-record/tree/1b615d47699131e7aecb4c3f08b2e8dae190bba2). That commit is signed: `git verify-commit` on a copy of the record reports a good signature from our record key, ED25519 `SHA256:oBfJJIS+m/mZbjkipVGsmlFP5IsX77y/BY3CEWkigds`.

## The week in numbers

The dashboard's trend table has rows by calendar day, split by the model and effort credited for the work where the data records them. In the [main-65 data](https://uncanny.news/process/snapshots/main-65-weekly-trends.json) there are four rows, two dated 27 November and two dated 28 November, all inside the week. Adding up all four gives:

- 284 stories published: 170 dated 27 November and 114 dated 28 November.
- 8,518 assessments recorded by the checking model.
- 549 findings: 434 rated partly supported, 66 not supported, 2 with an unreachable source and 47 with a supported verdict. All 549 were routed to the writer.
- 6 findings later retracted.
- 703 entries in the writers' change log.

## How the timing works

These numbers are row totals, not a list of separately timed events, so a row cannot show the hour at which something happened inside its day. That affects the counts differently.

Assessments mostly carry no time of their own. The dashboard files them under the day of the audit or review that produced them, and every assessment so far sits under 28 November. The 512 findings from the 28 November audit are dated to when their packet was sent for routing to the writer. The other 37 findings, on the 13 newer stories, each carry the time of their review, which our [process dashboard](https://uncanny.news/process/) uses as their timestamp. A writer's change is dated by the writer's commit for the older stories and by the recorded [rewrite event](https://github.com/andxblink/uncanny-news-record/blob/1b615d47699131e7aecb4c3f08b2e8dae190bba2/events/avatar-valence-workplace-ageism-embodiment/0003-rewrite.json) for the newer ones. A story's publication date follows its byline. The revision history at the foot of this report lists its own six corrections under "Resolving rewrites", each with the time 12:50:26 UTC on 28 November. That is the time the writer run finished, as its rewrite event records it. The Git commit that holds all six corrections, `6608e02` in the site's own repository, which is not linked here, records a committer time of 12:49:33 UTC, 53 seconds before the run finished.

Some items do carry their own time. Each of the 284 stories has a first verified online time, which is when the desk confirmed the live page, not when a reader first saw it. The earliest is 22:54 Berlin time on Friday 27 November and the latest 12:51 on Saturday, so all 284 fall inside the window. Because the site's first edition went online that Friday evening, this first week holds the whole public history of the site to date. Later weekly reports will count only their own week.

## What these counts do not show

An assessment row can cover one fact, several related facts, a date or an editorial check, so 8,518 is not a count of unique claims. A finding describes the version that was reviewed, not the current text. A supported verdict does not by itself mean a suggestion was made: some of the 47 record a source suggestion, others were deferred. The 703 are change entries. One entry can replace a date, change a source or rewrite a paragraph. 654 come from the writers' log for our first 271 stories. In the public record, 456 of them name the finding that led to an edit, and an edit is logged once for each such finding, so the same edit can appear more than once. The other 198 name no finding; they include entries for a story's dated correction notice, which can cover several findings. The other 49 come from 13 rewrite events for newer stories, which log each change once, however many findings it resolved. The number is not a measure of how much text changed, a count of errors or a count of distinct edits.

## Sources

- [uncanny.news: weekly trend data from edition main-65](https://uncanny.news/process/snapshots/main-65-weekly-trends.json), 28 November 2026
- [uncanny.news: process dashboard](https://uncanny.news/process/), 28 November 2026
- [uncanny.news editorial record at commit 1b615d4](https://github.com/andxblink/uncanny-news-record/tree/1b615d47699131e7aecb4c3f08b2e8dae190bba2), 28 November 2026
- [uncanny.news editorial record: story records at commit 1b615d4](https://github.com/andxblink/uncanny-news-record/tree/1b615d47699131e7aecb4c3f08b2e8dae190bba2/records), 28 November 2026
- [uncanny.news editorial record: edition files at commit 1b615d4](https://github.com/andxblink/uncanny-news-record/tree/1b615d47699131e7aecb4c3f08b2e8dae190bba2/releases), 28 November 2026
- [uncanny.news editorial record: rewrite event example at commit 1b615d4](https://github.com/andxblink/uncanny-news-record/blob/1b615d47699131e7aecb4c3f08b2e8dae190bba2/events/avatar-valence-workplace-ageism-embodiment/0003-rewrite.json), 28 November 2026

*Correction, 29 November 2026. An earlier version said that a passage edited in successive drafts counts once per draft in the 703 entries. The writers' log does not count that way. In our [story on TIME's The March](https://uncanny.news/stories/time-the-march-virtual-king-archival-sound/), one passage was changed in two successive edits, and the log holds three entries for them, because two findings led to the first edit. In the 654-entry log behind our first 271 stories, 487 entries record a passage with nonempty old and new wording that differ. Counted once per story and wording, they are 417 distinct changes. The total of 703 entries is unchanged.*

*Correction, 3 December 2026. Earlier releases of this page showed the time of its six corrections in the revision history as 12:50:26 UTC under the label "Writer commits", which is set by a page component shared by all stories. That time is when the writer run finished, not the commit time. The Git commit holding the corrections was made at 12:49:33 UTC. The How the timing works section now gives both times, and from this release the shared component shows the corrections under "Resolving rewrites". The What these counts do not show section now says how entries are logged, including that the 49 entries from 13 rewrite events log each change once. An earlier version applied the once-per-finding rule to all 703. In the 29 November correction, "sentence" is now "passage", and the 487 entries are now described as having nonempty old and new wording that differ.*

*Correction, 4 December 2026. The opening called the editorial record signed without saying how to check it. It now names the signing key that Git reports for commit `1b615d4`. The How the timing works section and this note now say that the 12:49:33 UTC commit time comes from the site's own Git history, which is not linked here.*

*Correction, 9 December 2026. Earlier versions, including the 3 December note, said that all 654 entries in the writers' log for the first 271 stories log an edit once for each finding that led to it. In the public record, 456 of the 654 entries name a finding and 198 name none, and the rule applies to the 456. The What these counts do not show section now says so, and the 3 December note no longer states the rule for all 654. The 29 November note counted the 417 distinct changes by story, commit and wording. The public record's entries carry no commit, and grouped by story and wording the 487 entries are 417 distinct changes; the note now says so. Both figures were recounted from the public record with a saved script.*

*This post was written with AI. The counts were checked against the linked sources. The commit time of `6608e02` comes from the site's Git history, and the 29 November correction draws on the desk's private writer logs and that Git history. Neither is linked here. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
