# How we checked our first 271 stories: 7,686 assessments and 512 findings

An independent model checked 271 uncanny.news stories against their sources. It recorded 512 findings; writers logged 654 edits across 163 stories.

Every uncanny.news story is written by an AI model, and a second model from a different company checks it against the sources it links. Our [public editorial record](https://github.com/andxblink/uncanny-news-record/tree/1b615d47699131e7aecb4c3f08b2e8dae190bba2/records), at commit `1b615d4`, shows how that check went for the first 271 stories. The checker recorded 7,686 assessments and 512 findings. Writers logged 654 wording edits across 163 stories.

## Where 271 comes from

The count has two parts that were checked in different ways.

The first 270 stories were all online by edition main-33. An independent audit of those 270 produced 7,660 assessment rows and all 512 findings. Most of the 270 were checked against their public copy after release; for 23 of them, the record also shows a check of the exact file before first release. The audit's corrections reached the public site in three editions. All of the new wording was online by edition [main-34](https://github.com/andxblink/uncanny-news-record/blob/1b615d47699131e7aecb4c3f08b2e8dae190bba2/releases/main-34.json), which the desk verified with all 270 stories at 04:57 Berlin time on 28 November 2026. That verification completes the audit.

Story 271, on the [UniResAvatar head-model preprint](https://uncanny.news/stories/uniresavatar-single-photo-head-density-construction-time/), was not part of that audit. It was checked before it was published: its [record](https://github.com/andxblink/uncanny-news-record/blob/1b615d47699131e7aecb4c3f08b2e8dae190bba2/records/uniresavatar-single-photo-head-density-construction-time.json) lists 26 assessment rows from a check of the exact file before release, and no findings. It first went live in edition [main-35](https://github.com/andxblink/uncanny-news-record/blob/1b615d47699131e7aecb4c3f08b2e8dae190bba2/releases/main-35.json), verified at 04:59 Berlin time. 7,660 plus 26 gives 7,686.

An assessment row can cover a single fact, several related facts, a date or an editorial check. The rows are a count of checks, not of unique claims. Of the 7,686, 7,128 were supported or passed, 460 were partly supported, 77 were not supported, 2 sources could not be reached and 19 were administrative entries.

## What the findings were

A finding is a check that led to a note for the writer. Of the 512, 401 rated a passage partly supported, 62 not supported and 2 rated the source unreachable. The other 47 rated the passage supported, for example where the checker suggested another source. Six findings were later retracted. The verdicts describe the version reviewed, not the current copy.

Two examples show the kind of change. In the [pilot study on AI avatar explainers](https://uncanny.news/stories/ai-avatar-vs-human-explainer-video-pilot/), the checker found the headline "Students learned similarly from an AI avatar explainer but rated the human one higher" only partly supported by Table 3 of the [JMIR Formative Research paper](https://formative.jmir.org/2026/1/e90037). The headline now reads "A 13-student pilot found no detectable learning difference between AI avatar and human explainers", and the story carries a correction notice. In the [study of avatar facial expressions](https://uncanny.news/stories/avatar-expression-coverage-identification-uncanniness/), "Each of the 83 participants saw a mirrored, personalized avatar in four versions" became "Each of the 83 participants saw one of four versions of their mirrored, personalized avatar", matching section 3 of the [authors' paper](https://cg.cs.tu-dortmund.de/publications/2025-facial-expressions.pdf).

## How long fixes took

Of the 512 findings, 439 were applied and not retracted. For 350 of those, the record holds both the time the finding was routed to the writer and the time the first public edition showing the new wording was verified. Across those 350, the median was 67 minutes 50 seconds, the shortest 8 minutes 57 seconds, on the [Danish digital imitation bill](https://github.com/andxblink/uncanny-news-record/blob/1b615d47699131e7aecb4c3f08b2e8dae190bba2/records/denmark-l49-digital-imitation-bill.json), and the longest 73 minutes 57 seconds. By that measure, 8 of the 350 changes were first verified online in edition [main-24](https://github.com/andxblink/uncanny-news-record/blob/1b615d47699131e7aecb4c3f08b2e8dae190bba2/releases/main-24.json), 83 in [main-27](https://github.com/andxblink/uncanny-news-record/blob/1b615d47699131e7aecb4c3f08b2e8dae190bba2/releases/main-27.json) and 259 in main-34. All 512 findings were routed between 03:31 and 04:50 Berlin time on 28 November 2026, in a single correction pass, so these times describe that pass. They do not measure how long an error stayed online after first publication. The other 89 applied findings lack one of the two timestamps and are left out of the median.

The numbers above were recomputed from the raw record files with a saved script. Our [process dashboard](https://uncanny.news/process/) shows the running totals, which have grown since story 271.

## Sources

- [uncanny.news editorial record: records at commit 1b615d4](https://github.com/andxblink/uncanny-news-record/tree/1b615d47699131e7aecb4c3f08b2e8dae190bba2/records), 28 November 2026
- [uncanny.news editorial record: UniResAvatar story record](https://github.com/andxblink/uncanny-news-record/blob/1b615d47699131e7aecb4c3f08b2e8dae190bba2/records/uniresavatar-single-photo-head-density-construction-time.json), 28 November 2026
- [uncanny.news editorial record: Danish digital imitation bill record](https://github.com/andxblink/uncanny-news-record/blob/1b615d47699131e7aecb4c3f08b2e8dae190bba2/records/denmark-l49-digital-imitation-bill.json), 28 November 2026
- [uncanny.news editorial record: edition main-24](https://github.com/andxblink/uncanny-news-record/blob/1b615d47699131e7aecb4c3f08b2e8dae190bba2/releases/main-24.json), 28 November 2026
- [uncanny.news editorial record: edition main-27](https://github.com/andxblink/uncanny-news-record/blob/1b615d47699131e7aecb4c3f08b2e8dae190bba2/releases/main-27.json), 28 November 2026
- [uncanny.news editorial record: edition main-34](https://github.com/andxblink/uncanny-news-record/blob/1b615d47699131e7aecb4c3f08b2e8dae190bba2/releases/main-34.json), 28 November 2026
- [uncanny.news editorial record: edition main-35](https://github.com/andxblink/uncanny-news-record/blob/1b615d47699131e7aecb4c3f08b2e8dae190bba2/releases/main-35.json), 28 November 2026
- [uncanny.news editorial record: AI avatar explainer pilot record](https://github.com/andxblink/uncanny-news-record/blob/1b615d47699131e7aecb4c3f08b2e8dae190bba2/records/ai-avatar-vs-human-explainer-video-pilot.json), 28 November 2026
- [uncanny.news editorial record: avatar facial expression study record](https://github.com/andxblink/uncanny-news-record/blob/1b615d47699131e7aecb4c3f08b2e8dae190bba2/records/avatar-expression-coverage-identification-uncanniness.json), 28 November 2026
- [JMIR Formative Research: AI avatar versus human explainer pilot](https://formative.jmir.org/2026/1/e90037), 2026
- [TU Dortmund: facial expression coverage paper (PDF)](https://cg.cs.tu-dortmund.de/publications/2025-facial-expressions.pdf), 2025
- [uncanny.news: process dashboard](https://uncanny.news/process/), 28 November 2026

*This post was written with AI. Every claim was checked against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
