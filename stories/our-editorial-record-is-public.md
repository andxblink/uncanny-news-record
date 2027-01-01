# Our editorial record is public: what you can verify, and what it cannot show

Our exported checks and corrections sit in a signed public Git repository. Its manifest lists 893 file hashes, and a later index shows edition main-58 anchored in Bitcoin block 977,933. The report also sets out what the desk's own verification runs found.

The record of how uncanny.news stories were checked and corrected is now a public Git repository, [uncanny-news-record](https://github.com/andxblink/uncanny-news-record) on GitHub. It holds the public text of each story, one JSON record per story with its sources, assessments, findings and revisions, and one file per verified public edition. This report describes the repository at commit [`1b615d4`](https://github.com/andxblink/uncanny-news-record/tree/1b615d47699131e7aecb4c3f08b2e8dae190bba2), made at 12:54 Berlin time on 28 November 2026, unless it names a later commit.

## What the repository contains

At that commit there are 284 story records, 284 story texts and 61 release files, for editions main-03 to main-63. Thirteen newer stories also keep numbered event files for drafting, review, publication and live checks. Eleven of them also have rewrite events. The other two, on markerless jaw tracking and on refreshing clothing on avatars, went from review straight to publication.

The public files give only a partial account of the desk’s work. As the [README](https://github.com/andxblink/uncanny-news-record/blob/1b615d47699131e7aecb4c3f08b2e8dae190bba2/README.md) explains, the export excludes passages that exist only in the production system. Some assessment entries omit the text of the claim, its sources or both. If a field is blank or marked `unrecorded`, the files contain too little information to establish its value. The README says the desk’s policy is to leave those gaps in place when it updates the record.

## The Git and manifest checks

The README lists the commands for checking the record. On 28 November 2026 at 13:09 Berlin time, the desk ran its Git and manifest checks in a new temporary directory on a copy of the repository at the pinned commit, with Git 2.53 and OpenSSH 10.2. The timestamp client was not installed for that run, so the timestamp checks below were separate runs.

- The signers file matched the published key byte for byte, and its fingerprint was `SHA256:oBfJJIS+m/mZbjkipVGsmlFP5IsX77y/BY3CEWkigds`.
- All 100 commits in the history were marked G, a good SSH signature from that key, and `git verify-commit` passed on the pinned commit.
- `sha256sum -c manifest.sha256` checked the 893 listed files and finished without a mismatch.

A good signature shows that the holder of that key made the commit. It does not confirm the key itself. The README asks readers to compare the fingerprint with a copy obtained some other way, since anyone who could change the README could also change the key it prints.

## Timestamps: three sets of evidence

Each release file and the initial manifest has an [OpenTimestamps](https://opentimestamps.org/) proof. The answer to "is it anchored?" depends on which files are checked, so they are kept apart here.

The pinned files do not change. At commit `1b615d4`, the [timestamp index](https://github.com/andxblink/uncanny-news-record/blob/1b615d47699131e7aecb4c3f08b2e8dae190bba2/timestamps/index.json) lists all 62 entries as pending. Pending means calendar servers accepted the commitment. It does not yet show that the file existed by a given Bitcoin block.

The record has moved on since the pin. Its [index at commit `14ac70a`](https://github.com/andxblink/uncanny-news-record/blob/14ac70afaaf72385285b6cf4864df7d9c0d7a8c0/timestamps/index.json), made at 13:20 Berlin time and signed with the same key, lists main-58 as anchored in Bitcoin block 977,933 and the other 61 entries as still pending.

The desk also upgraded copies of the pinned proofs itself, with opentimestamps-client 0.8.0, leaving the committed files untouched. At 13:17 Berlin time it upgraded two. The proof for main-03 came back complete and the proof for the newest edition, main-63, did not: two calendars reported its commitment in Bitcoin transactions waiting for six confirmations. By 13:41 it had upgraded copies of all 62 pinned proofs again, without a local cache, and all 62 had come back complete. The initial manifest and editions main-03 to main-58 point to block 977,933, dated 12:33 Berlin time ([Blockstream](https://blockstream.info/block/000000000000000000006850acb1cc16940949ec3a178b33d4bace7ad91e909a), [mempool.space](https://mempool.space/block/000000000000000000006850acb1cc16940949ec3a178b33d4bace7ad91e909a)). Editions main-59 to main-63 point to block 977,936, dated 13:10 ([Blockstream](https://blockstream.info/block/00000000000000000000360a2dd0b6d2a6e2c650e4c5d577c16e41b6deed8457), [mempool.space](https://mempool.space/block/00000000000000000000360a2dd0b6d2a6e2c650e4c5d577c16e41b6deed8457)). The two explorers report the same Merkle root for each block, and it matches the root the proof for main-03 requires for block 977,933.

These checks have limits. The desk compared block data through two public explorers, not through its own Bitcoin node. A block's time is set by the miner and is approximate. A complete proof shows only that a release file existed by that block, not when the edition was checked or published. Readers do not have to wait for the record to publish upgraded proofs: the README shows how to upgrade a copy and check it.

## Licence

In this repository, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) covers the editorial text that Uncanny News wrote and the original data it produced. If you reuse that material, you must name Uncanny News as the source, include a link to the licence and describe any changes you made. Material from others falls outside that licence. The original rights still apply to passages quoted from other sources and to media the record refers to. For photographs and other media, follow the credit published with each story.

The [rights file](https://github.com/andxblink/uncanny-news-record/blob/1b615d47699131e7aecb4c3f08b2e8dae190bba2/rights.json) lists the terms for every file Git tracks. For all 18 illustrations, the licence covers the finished artwork. Indian Type Foundry retains the rights to the design of the Switzer typeface. The file credits the named calendar servers with supplying the timestamp attestations.

## Sources

- [GitHub: uncanny-news-record at commit 1b615d4](https://github.com/andxblink/uncanny-news-record/tree/1b615d47699131e7aecb4c3f08b2e8dae190bba2), 28 November 2026
- [uncanny-news-record: README at commit 1b615d4](https://github.com/andxblink/uncanny-news-record/blob/1b615d47699131e7aecb4c3f08b2e8dae190bba2/README.md), 28 November 2026
- [uncanny-news-record: timestamp index at commit 1b615d4](https://github.com/andxblink/uncanny-news-record/blob/1b615d47699131e7aecb4c3f08b2e8dae190bba2/timestamps/index.json), 28 November 2026
- [uncanny-news-record: timestamp index at commit 14ac70a](https://github.com/andxblink/uncanny-news-record/blob/14ac70afaaf72385285b6cf4864df7d9c0d7a8c0/timestamps/index.json), 28 November 2026
- [uncanny-news-record: rights file at commit 1b615d4](https://github.com/andxblink/uncanny-news-record/blob/1b615d47699131e7aecb4c3f08b2e8dae190bba2/rights.json), 28 November 2026
- [OpenTimestamps](https://opentimestamps.org/), accessed 28 November 2026
- [Blockstream: Bitcoin block 977,933](https://blockstream.info/block/000000000000000000006850acb1cc16940949ec3a178b33d4bace7ad91e909a), 28 November 2026
- [mempool.space: Bitcoin block 977,933](https://mempool.space/block/000000000000000000006850acb1cc16940949ec3a178b33d4bace7ad91e909a), 28 November 2026
- [Blockstream: Bitcoin block 977,936](https://blockstream.info/block/00000000000000000000360a2dd0b6d2a6e2c650e4c5d577c16e41b6deed8457), 28 November 2026
- [mempool.space: Bitcoin block 977,936](https://mempool.space/block/00000000000000000000360a2dd0b6d2a6e2c650e4c5d577c16e41b6deed8457), 28 November 2026
- [Creative Commons: Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/), accessed 28 November 2026

*Correction, 3 December 2026. The summary said that signatures and hashes verify and that fresh timestamp upgrades reach Bitcoin, without saying that these are results of the desk's own runs on 28 November. It now says so. The Git checks are described as run on a copy of the repository in a new temporary directory, since the run log does not record the clone itself. The timestamp section said the Merkle root required by every proof matched both explorers. The run logs show that check for main-03 and block 977,933, and show that both explorers agree on the root of each block, so the section now says that. The times, tool versions and counts in this report match the desk's run logs.*

*Correction, 3 December 2026 (second). The summary said that in the desk's own runs on 28 November, signatures and hashes verified and upgraded copies of the timestamp proofs reached Bitcoin. Readers see that summary on pages where the desk's run logs are not described, so it now states only what the public record itself shows: the manifest's 893 file hashes and the later index that lists main-58 in block 977,933. The desk's run results are given, with their limits, in the body.*

*Correction, 2 January 2027. We changed the lead image’s alt text from “An open archive drawer containing folders in blue pixels” to “An open archive drawer in blue pixels” because individual folders are indistinct in the pixel illustration.*

*Correction, 2 January 2027 (second). The earlier text reproduced wording from the README without quotation marks. We rewrote the passages on gaps in the record and on the licence. The substance is unchanged.*

*This post was written with AI. Its claims were checked against the linked sources. The results of the desk's own verification runs were checked against the desk's run logs, which this post does not link. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
