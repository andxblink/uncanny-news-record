---
name: uncanny-news
description: Search, read and cite uncanny.news stories and their public editorial record (sources, checks, findings, revisions, signed releases). Use when a task needs reporting from uncanny.news on synthetic people, AI avatars, deepfakes, voice cloning or the uncanny valley, or asks how an uncanny.news story was checked or corrected.
---

# uncanny.news and its editorial record

uncanny.news publishes news and research about the realness of people and avatars. Its stories are written with AI and checked against their linked sources. This skill tells you where the data is, how to search it, what the check data means and how to cite it.

Everything here is public and read-only. No key or login is needed.

## Where things are

| What | Where | Use it for |
| --- | --- | --- |
| Story index | https://uncanny.news/api/v1/stories.json | Searching titles, descriptions, sections and dates |
| One story | `https://uncanny.news/api/v1/stories/{slug}.json` | Text, sources, check data and revision history of one story |
| Section summaries | https://uncanny.news/api/v1/summaries.json | One summary per section of what our reporting there shows, rewritten as a whole on each update; also the site's home page |
| One summary | `https://uncanny.news/api/v1/summaries/{section}.json` | Its Markdown, the stories it cites and how summaries are written (`about`) |
| Schema | https://uncanny.news/api/v1/schema.json | Field meanings |
| Site index | https://uncanny.news/llms.txt | Links to every story, guide and process page |
| Full text | https://uncanny.news/llms-full.txt | Every story and guide in one plain-text file (about 1.3 MB) |
| Editorial record | https://github.com/andxblink/uncanny-news-record | Signed per-story records, events, releases and timestamps |

The site and its API are rebuilt with each release, so they show the current public text. The record repository holds the signed history; its [README](https://github.com/andxblink/uncanny-news-record/blob/main/README.md) explains what each folder holds, where coverage is uneven, and how to verify signatures and hashes.

## Search

Start with the story index. Each entry has `slug`, `title`, `description`, `published`, `originalDate`, `section`, `url`, `api`, `sources`, `record` and `revisionHistory`.

```sh
# Stories whose title or description mentions voice cloning, newest first
curl -s https://uncanny.news/api/v1/stories.json \
  | jq -r '.stories[] | select((.title + " " + .description) | test("voice clon"; "i")) | "\(.published)  \(.slug)  \(.title)"'

# Everything in the Rules section
curl -s https://uncanny.news/api/v1/stories.json | jq -r '.stories[] | select(.section == "Rules") | .url'
```

```python
import json, urllib.request
index = json.load(urllib.request.urlopen("https://uncanny.news/api/v1/stories.json"))
hits = [s for s in index["stories"] if "deepfake" in (s["title"] + " " + s["description"]).lower()]
```

Sections are News, Science, Screen, Brands, Rules, Surveys and Voices. For an overview of a section, read its summary first (`/api/v1/summaries/{section}.json`, section in lower case), then the stories it links. Summaries are written with AI from published stories only; cite the story for any fact, not the summary. For words that appear only in story bodies, search `llms-full.txt`, or the Markdown in the record's `stories/` folder.

## Read one story

`https://uncanny.news/api/v1/stories/{slug}.json` returns `{"version": "1", "story": {...}}` with:

- `markdown`: the story body, including any dated correction notes at its end.
- `sources`: the links under the story's Sources heading, each with `title`, `url` and `note` (usually a date).
- `verification`: the facts shown at the top of the story's revision history (see below).
- `findings`: each claim a checker flagged, with its verdict, disposition, wording changes and times.
- `history`: editions and checks in order (draft, check, rewrite, revision, publication, live-check, metadata), with model, effort, verdict, commit and hashes where recorded.
- `record`: links to the story's JSON and Markdown in the editorial record.

## What the check data means

Read these fields literally. They say what was recorded, not that a claim is true.

- `verification.checker` and `checkerEffort` name the AI model and effort of the latest linked check of the story's claims against its linked sources. Earlier checks, possibly by other models, are in `history` and `findings` (each finding names its `flagger`). `writer` and `writerEffort` name the model that wrote it. A `null` value means the record does not establish it.
- `verification.currentCopyChecked` is `true` when the last checked text is the current story text.
- `verification.checkTiming` says when the check ran relative to publication, as recorded. For many early stories it reads "Independent public-copy audit; first-publication check timing unconfirmed": the checked text is the public one, and this field does not confirm when, or whether, a check ran before first publication. The [AI disclosure](https://uncanny.news/legal/ai-disclosure/) gives how many early stories, and from which editions, had a documented check before release; it does not name them.
- `verification.checks` counts assessment rows. `findings` counts claims a checker flagged; `findingVerdicts` splits them by verdict (`partly`, `not supported` and so on); `retracted` counts findings later withdrawn.
- In `findings`, `disposition` says what happened next, for example "Writer applied a correction", "Writer amendment recorded", "No wording change needed", "Deferred" or "Finding retracted". `changes` gives the old and new wording where one was recorded.

For any claim that matters to your task, open the linked primary source yourself; uncanny.news reports what its sources say.

To check that a record file is the signed one, follow the README's "Verify" section (signed commits, `manifest.sha256`, OpenTimestamps proofs). Signatures show who committed a file; they do not prove the record is complete or a source is true.

## Cite

Cite the story page for uncanny.news reporting, and the primary source for the underlying fact:

> Uncanny News. "Remote experts steered a tabletop avatar's gaze best from inside its head." uncanny.news, 10 December 2026. https://uncanny.news/stories/tabletop-avatar-gaze-remote-experts/

Story text can change through dated corrections. When you rely on a specific version or on check data, also cite the editorial record at a pinned commit, not `main`, as the record README does:

> Uncanny News. "Editorial record: tabletop-avatar-gaze-remote-experts." Commit 921a8be. https://github.com/andxblink/uncanny-news-record/blob/921a8be/records/tabletop-avatar-gaze-remote-experts.json

Use the full 40-character commit when you can. Get it with `git ls-remote https://github.com/andxblink/uncanny-news-record.git refs/heads/main`.

Uncanny News licenses its own editorial text and original data under CC BY 4.0. Third-party quotations and referenced media keep their original rights, and that includes story images credited to others: check the credit under each image before reusing it. Corrections and questions: hello@uncanny.news.

## Install

Copy this folder (`skills/uncanny-news/`) into your agent's skills directory, for example `~/.claude/skills/uncanny-news/` for Claude Code. The examples need `curl` and `jq` or Python, and `git` for the commit lookup.
