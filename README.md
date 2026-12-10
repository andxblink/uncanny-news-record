# Uncanny News editorial record

The public, signed record of how stories on [uncanny.news](https://uncanny.news/) were checked and corrected. How we work: [/process/](https://uncanny.news/process/). How we use AI: [/legal/ai-disclosure/](https://uncanny.news/legal/ai-disclosure/).

All counts and ranges in this README describe commit `68d74ce`. Later commits add to them.

## What you can check

For each story, the record holds the checks and changes we documented, where they are available, so you can compare them with the cited sources yourself. The files show what was recorded, not everything that happened. Coverage is uneven:

- Some assessment rows lack claim wording or sources. In `records/uniresavatar-single-photo-head-density-construction-time.json`, one row has no wording, no sources and the verdict `PASS`.
- An assessment does not always involve a wording change. Old and new wording appears only where a finding or revision records it.
- Passages kept only in production are left out of the export.
- Writer effort is empty in 170 of 279 records.
- The eight stories recorded after the baseline keep their model, effort and changes in `events/<slug>/`, not in an inline `writerChanges` list.

An empty field or `unrecorded` means the files do not establish that value. Our policy is not to fill such gaps in later. The `stories/` Markdown is the public text with front matter and local links normalized, not a byte-for-byte copy of the source files.

## For AI agents

- [llms.txt](https://uncanny.news/llms.txt) links every story, guide and process page; [llms-full.txt](https://uncanny.news/llms-full.txt) holds the full text of all stories and guides.
- A read-only JSON API, rebuilt with each site release: [index](https://uncanny.news/api/v1/index.json), [story list](https://uncanny.news/api/v1/stories.json), one file per story at `https://uncanny.news/api/v1/stories/{slug}.json`, and a [schema](https://uncanny.news/api/v1/schema.json).
- `skills/uncanny-news/SKILL.md` is an Agent Skill that explains how to search and cite the stories and this record. Copy the `skills/uncanny-news/` folder into your agent's skills directory.

## Map

- `stories/` holds the public Markdown of each story.
- `records/` holds one JSON per story: sources, assessments, findings and revisions, as recorded.
- `events/` holds the numbered event files (draft, review, rewrite, publication, live check) for stories recorded after the baseline. Each has a `.sha256` file listing the specific files to verify at that event's commit.
- `releases/` holds one JSON per verified public edition, main-03 to main-57, with the story HTML hashes from its release receipt.
- `release-events/` holds the edition events signed after the baseline, each with a `.sha256` file for the event and release.
- `illustrations/` holds the original illustrations we publish.
- `timestamps/` holds OpenTimestamps proofs for each release file and the initial manifest, indexed in `index.json`.
- `verification/` holds the signers file and short verification notes.
- `skills/` holds the Agent Skill described above.
- `rights.json` lists rights entries for every tracked path.
- `manifest.sha256` lists the SHA-256 of every other tracked file. It does not list itself; the signed Git tree covers it.

## Verify

Tested with Git 2.53, OpenSSH 10.2, GNU coreutils, Python 3.12 and opentimestamps-client 0.8.0, which needs Python 3.11 or later. SSH signing needs Git 2.34 or later, and Git's [2.34.0 release notes](https://github.com/git/git/blob/v2.34.0/Documentation/RelNotes/2.34.0.txt) rule out OpenSSH 8.7.

The signing key is `ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIBBZ6BwwVgkeQQgu2K2lpjiB1GBZnSwH5VhL80rqd4Ui`, fingerprint `SHA256:oBfJJIS+m/mZbjkipVGsmlFP5IsX77y/BY3CEWkigds`. Anyone who could change this README could change both values, so compare the fingerprint with a copy you get from us some other way before you trust the signatures.

```sh
git clone https://github.com/andxblink/uncanny-news-record.git
cd uncanny-news-record

# Run as a script: stop unless the signers file is exactly the one key above
printf '%s\n' 'record namespaces="git" ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIBBZ6BwwVgkeQQgu2K2lpjiB1GBZnSwH5VhL80rqd4Ui' | cmp - verification/signers || exit 1
cut -d' ' -f3- verification/signers | ssh-keygen -lf -

# One line per commit; G means a good signature from that key
git -c gpg.format=ssh -c gpg.ssh.allowedSignersFile=verification/signers log --format='%G? %h %s'
git -c gpg.format=ssh -c gpg.ssh.allowedSignersFile=verification/signers verify-commit HEAD

# All listed files match (files you add locally are not detected)
sha256sum -c manifest.sha256

# An event's .sha256 lists the files to verify at that event's commit
git checkout -q 8790e4e
sha256sum -c events/deskmate-audio-coupling-avatar-apparatus/0001-draft.sha256
git checkout -q main

# A release timestamp: proof in timestamps/, target in releases/
ots verify -f releases/main-57.json timestamps/main-57.json.ots
```

At commit 68d74ce, all 56 proofs in `timestamps/index.json` are pending, and the last command exits 1 with "Pending confirmation in Bitcoin blockchain". Pending means a calendar accepted the commitment. It does not show that no block contains it yet, and it does not show when the file was made. Try again later. Upgrade a copy, because an upgrade rewrites the proof and then `sha256sum -c` fails on it:

```sh
tmp=$(mktemp -d)
cp timestamps/main-57.json.ots "$tmp/"
ots upgrade "$tmp/main-57.json.ots"
ots verify -f releases/main-57.json "$tmp/main-57.json.ots"
ots --no-bitcoin verify -f releases/main-57.json "$tmp/main-57.json.ots"
```

`ots upgrade` also exits 1 while the proof is pending. Once a Bitcoin attestation exists, `ots verify` checks it independently against a synchronized Bitcoin Core node it can reach. Without a node, `ots --no-bitcoin verify` prints the block height and Merkle root for you to check by hand. A confirmed proof shows that the release file existed by that block's time. It does not show when the edition was checked or published. In the release JSON, `verifiedAt` records the public verification time and, where available, `activatedAt` records activation.

## Worked example

From `records/denmark-l49-digital-imitation-bill.json`, on Denmark's bill L 49 to protect personal characteristics against shared realistic digital imitations:

- The sources were the [culture ministry's announcement](https://kum.dk/aktuelt/nyheder/kulturminister-vil-daemme-op-for-delinger-af-digitale-efterligninger-fra-aarsskiftet) and [Parliament's open-data record for case 106034](https://oda.ft.dk/api/Sag(106034)?$expand=Sagsstatus). The record lists L 49 with the status "Betænkning afgivet" (committee report issued), last updated 25 November 2026. L 49 is a bill, not an enacted law.
- Assessment `3c57c8a246556b` on edition main-21 rated the sentence on the satire exception `partly` supported.
- The finding (GPT-6.2 Astra, high, flagged 2026-11-28 02:31:46 UTC) checked the scope of the third paragraph under "Fakta om lovforslaget" in the announcement. That paragraph separates serious danger to rights or interests from concrete danger to life or property.
- Old: "the exception does not apply if the imitation is misinformation that can concretely cause serious danger to others’ rights or essential interests, or to life or property."
- New: "the exception does not apply if the imitation is misinformation that can concretely cause serious danger to others’ rights or essential interests, or can create a concrete danger to life or property."
- Claude Opus 5.5 at medium effort rewrote it at 02:37:49 UTC. Edition main-24 was publicly verified at 2026-11-28 02:40:43 UTC. `releases/main-24.json` gives the story HTML SHA-256 `d980b0733e2f613d47e5b0ebee0f09793f2f0847778d54578ec7e9a6ba762511`. The [public story](https://uncanny.news/stories/denmark-l49-digital-imitation-bill/) carries the correction note.

## Models

Every record names Claude Opus 5.5 as writer and GPT-6.2 Astra at high effort as checker. Writer effort is medium where recorded. Some event rows have no model or effort. A missing or `unrecorded` value means unknown. The files record who was credited for each step. They do not independently prove which provider ran a historical step.

## Commits

The root commit `926bfc5`, "Import the verified Uncanny News editorial record", is a baseline imported in bulk: 271 stories and records, releases main-03 to main-46, illustrations and rights. Its events were not signed one by one when they happened.

After the baseline, each recorded writing, check, publication or verification event gets its own signed commit with `Role`, `Model`, `Effort` and `Event-Time` trailers. A sync adds these commits when it receives new release receipts, and one sync can batch several events and releases. All 51 event commits at 68d74ce carry the same commit time, 11:09:23 UTC. `Event-Time` is when the work happened, and the commit date is when it entered the archive. For example, commit `8790e4e` adds `events/deskmate-audio-coupling-avatar-apparatus/0001-draft.json` with `Event-Time: 2026-11-28T10:31:21.823000Z`, matching the event's `at` field, before the baseline commit at 10:35:41 UTC. The root commit and the timestamp commits ("Record detached OpenTimestamps evidence") have no `Event-Time` trailer.

Signatures show that a commit came from the key holder. They do not prove that the record is complete or that the sources are true.

## Contact

Corrections and questions: [hello@uncanny.news](mailto:hello@uncanny.news).

## Cite

Cite a pinned commit, not `main`:

> Uncanny News. "Editorial record: denmark-l49-digital-imitation-bill." Commit 68d74ce. https://github.com/andxblink/uncanny-news-record/blob/68d74ce46ecb136bffb41feae30d99a329d547c1/records/denmark-l49-digital-imitation-bill.json

## Licence

Uncanny News licenses its own editorial text and original data under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit Uncanny News, link the licence and identify changes. Third-party quotations and referenced media retain their original rights. Each of the 18 illustrations here has its own rights entry with creator and terms. In `rights.json`, 271 story entries supply article and credit URLs, 18 of them with a local illustration path. The eight newest list terms only. For other media, check the credit on the published story. Switzer typeface design rights remain with Indian Type Foundry.
