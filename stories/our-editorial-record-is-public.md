# Our editorial record is public: what you can verify, and what is still pending

Every check and correction we recorded is in a signed public Git repository. Signatures and file hashes verify; the Bitcoin timestamps are still pending.

The record of how uncanny.news stories were checked and corrected is now a public Git repository, [uncanny-news-record](https://github.com/andxblink/uncanny-news-record) on GitHub. It holds the public text of each story, one JSON record per story with its sources, assessments, findings and revisions, and one file per verified public edition. This report describes the repository at commit [`1b615d4`](https://github.com/andxblink/uncanny-news-record/tree/1b615d47699131e7aecb4c3f08b2e8dae190bba2), made at 12:54 Berlin time on 28 November 2026.

## What the repository contains

At that commit there are 284 story records, 284 story texts and 61 release files, for editions main-03 to main-63. Thirteen newer stories also keep numbered event files for drafting, review, rewrite, publication and live checks. The [README](https://github.com/andxblink/uncanny-news-record/blob/1b615d47699131e7aecb4c3f08b2e8dae190bba2/README.md) is open about gaps: some assessment rows lack claim wording or sources, and an empty field means the files do not establish that value. Gaps are not filled in later.

## What we ran, and what it showed

The README lists the commands for checking the record. On 28 November 2026 at 13:09 Berlin time, the desk ran them on a fresh clone checked out at the pinned commit, with Git 2.53 and OpenSSH 10.2.

- The signers file matched the published key byte for byte, and its fingerprint was `SHA256:oBfJJIS+m/mZbjkipVGsmlFP5IsX77y/BY3CEWkigds`.
- All 100 commits in the history reported a good SSH signature from that key, and `git verify-commit` passed on the pinned commit.
- `sha256sum -c manifest.sha256` reported every one of the 893 listed files as matching.

A good signature shows that the holder of that key made the commit. It does not confirm the key itself. The README asks readers to compare the fingerprint with a copy obtained some other way, since anyone who could change the README could also change the key it prints.

## Timestamps: submitted, not## Timestamps: one anchored, the rest pending in the record

Each release file and the initial manifest has an [OpenTimestamps](https://opentimestamps.org/) proof. At the pinned commit, the [timestamp index](https://github.com/andxblink/uncanny-news-record/blob/1b615d47699131e7aecb4c3f08b2e8dae190bba2/timestamps/index.json) lists all 62 entries as pending. Pending means calendar servers accepted the commitment. It does not yet show that the file existed by a given Bitcoin block.

At 13:17 Berlin time, the desk upgraded copies of two proofs with opentimestamps-client 0.8.0, leaving the committed files untouched. The proof for edition main-03 came back complete. It points to Bitcoin block 977,933, and the block's Merkle root, as reported by the public block explorers Blockstream and mempool.space, matches the one the proof requires. That block is dated 12:33 Berlin time on 28 November 2026, so it shows that the main-03 release file existed by then. The proof for the newest edition, main-63, was not yet complete: two calendars reported its commitment in Bitcoin transactions waiting for six confirmations.

The committed proofs have not been updated, so readers who check them today will see pending entries until the record publishes upgraded copies. A complete proof shows only that a release file existed by a block's time, not when the edition was checked or published.

canny News licenses its own editorial text and original data in the repository under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): credit Uncanny News, link the licence and say what was changed. The licence does not extend to third-party material. Quotations from sources and referenced media keep their original rights. The [rights file](https://github.com/andxblink/uncanny-news-record/blob/1b615d47699131e7aecb4c3f08b2e8dae190bba2/rights.json) gives terms for each tracked path. Its 18 illustration entries cover the finished illustration, while the design rights in the Switzer typeface remain with Indian Type Foundry. Timestamp attestations come from the named calendar servers. For photos and other media in stories, the credit on each published story applies.

## Sources

- [GitHub: uncanny-news-record at commit 1b615d4](https://github.com/andxblink/uncanny-news-record/tree/1b615d47699131e7aecb4c3f08b2e8dae190bba2), 28 November 2026
- [uncanny-news-record: README at commit 1b615d4](https://github.com/andxblink/uncanny-news-record/blob/1b615d47699131e7aecb4c3f08b2e8dae190bba2/README.md), 28 November 2026
- [uncanny-news-record: timestamp index at commit 1b615d4](https://github.com/andxblink/uncanny-news-record/blob/1b615d47699131e7aecb4c3f08b2e8dae190bba2/timestamps/index.json), 28 November 2026
- [uncanny-news-record: rights file at commit 1b615d4](https://github.com/andxblink/uncanny-news-record/blob/1b615d47699131e7aecb4c3f08b2e8dae190bba2/rights.json), 28 November 2026
- [OpenTimestamps](https://opentimestamps.org/)
- [Blockstream: Bitcoin block 977,933](https://blockstream.info/block/000000000000000000006850acb1cc16940949ec3a178b33d4bace7ad91e909a), 28 November 2026
- [mempool.space: Bitcoin block 977,933](https://mempool.space/block/000000000000000000006850acb1cc16940949ec3a178b33d4bace7ad91e909a), 28 November 2026
- [Creative Commons: Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/)

*This post was written with AI. Every claim was checked against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
