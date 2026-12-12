---
name: weekly-digest
description: Write the blog's Weekly Digest on agentic AI as a new file in _digests/ and open a pull request for Krishna to review. Use for the scheduled Friday run, or when asked to write, redo or backfill a digest issue for a given Saturday.
---

# Weekly Digest

One issue a week, published on Saturday on Krishna's blog (Jekyll, GitHub Pages).
This file is the single source of truth for how an issue is written. Change the
format here, by pull request, not in the scheduled task's prompt.

## Inputs

- **Publish date**: the coming Saturday (or the date you were given). Call it `PUB`.
- **Coverage window**: the 7 days ending the day before `PUB` (Saturday → Friday).
  Issue #01 was the exception (covered Dec 5–12, published Sunday Dec 13).
- `_data/digest_sources.yml`: the watchlist of practitioners, labs and topics.
- The last 4 files in `_digests/`: read them so nothing they covered is repeated.
- `_skills/weekly-digest/template.md`: the front-matter skeleton.

## Steps

1. **Check for an open digest pull request.** If last week's is still open, do not
   stack another draft on it silently: still write this week's issue, and say in
   the new pull request's notes that the previous one is unmerged.
2. **Research the window.** Search each watchlist source and topic separately,
   plus a discovery pass for anyone widely discussed this week who writes from
   hands-on experience. Prefer original sources (the lab's own post, the
   author's own blog, the changelog, the paper) over aggregators and reposts.
3. **Pick 10–15 items** across the sections below. Fewer than 5 good items means
   a short issue with an `intro` that says it was a light week. Never pad.
4. **Verify every item** before it goes in (see Checks). Anything you could not
   verify goes in the pull-request notes, not in the issue.
5. **Write the issue** at `_digests/PUB-agentic-ai-digest.md` from the template.
6. **Validate**: the YAML parses, every `anchor` in `top3` matches an item `id`,
   dates are in the window, at most 2 paywalled items.
7. **Open a pull request** on branch `digest/PUB` with the notes described below.
   Never commit to `main`. Krishna reviews, edits and merges; GitHub Actions
   publishes on merge.

## Sections (in this order, keep all of them)

| Section title | What goes in |
|---|---|
| `Releases and innovations` | Launches and releases. Up to 5 items, plus `briefs` for smaller ones |
| `Trends` | 2–3 patterns seen across several sources this week |
| `What practitioners are saying` | Posts and talks by people, not only the watchlist |
| `Coding-agent patterns and best practices` | Concrete, actionable practices |
| `Examples to study` | Repos, demos, write-ups, papers |
| `Try this weekend` | 1–2 small experiments a reader can finish in an hour or two. No source needed |

`Top 3 this week` (front matter `top3`) points at three items in the sections
above by `anchor` → item `id`. Each Top 3 line is one sentence on why it matters.

**Do not write `recommends`.** "Krishna recommends" is Krishna's own, optional
section. Leave `recommends: []` and suggest candidates in the pull-request notes.

## Item format

Each item has: `type`, `headline`, `summary` (2–3 sentences), `why` (one line,
"why it matters"), `source` (author and/or publication), `date` (YYYY-MM-DD,
the source's own date), `url` (the original). Optional: `id` (anchor),
`links` (extra `{label, url}`), `paywall: true`, `worth_revisiting: true`
(for an older item that's newly relevant; the date stays the original one).

Types: `Release`, `Pattern`, `Paper`, `Repo`, `Post`, `Talk`, `Guide`, `Tool`.
The layout only shows type chips in sections that mix types, so pick the type
that's true; don't force variety.

`briefs` (Releases section only): one-line items `{text, date, url}` for
smaller news. Bold the product name with `**...**`.

## Writing rules

- **Own words.** Paraphrase everything. At most one short quote (under 15
  words) per source, and only when the exact wording matters. Never copy
  sentences from a source.
- **Credit.** Name the author and publication, and link the original.
- **No borrowed images.** Text only.
- **Real people.** Attribute an opinion to someone only with a link to their own
  words.
- **Paywalls.** Look for a free version first (author's blog, arXiv preprint)
  and link that. Otherwise include it only if the public part is enough to
  summarise accurately, mark it `paywall: true`, and keep it to 1–2 per issue.
- **Readers, not Krishna.** The issue is public: no references to Krishna's own
  projects or setup. Personal suggestions go in the pull-request notes.
- **Plain English.** Short sentences, define jargon once, no hype words.
- **Dates.** Every item dated inside the window unless `worth_revisiting: true`.

## Checks (before opening the pull request)

For every item:
- The link opens and is the original source (not an aggregator).
- The claim in `summary` actually appears in that source; numbers match.
- The source's date is inside the window (or the item is marked worth revisiting).
- No source is quoted more than once; no sentence copied from it.

Last issue's lesson: a CVE from July was presented as news because an article
about it ran this week. Check the underlying event's date, not just the article's.

## Pull-request notes (description, never published)

```
## Weekly Digest · Issue #NN · PUB
Covers: <window> · <n> items · <n> sources scanned

### Candidates for "Krishna recommends"
- ...

### Unsure / please check
- <item>: <what couldn't be verified>

### Dropped
- <item>: <reason>

### New voices worth adding to the watchlist
- ...

### For you (private)
- 1–2 ideas to try in your own projects (LangGraph, Copilot setup)

### Previous digest PR
- merged / still open (#)
```

## Disclosure

The issue page footer already shows: "Researched and summarised with Claude's
assistance, then reviewed and edited by Krishna." Do not add another one.

## Corrections

If an issue is wrong after publishing, edit it and add a dated note to
`corrections:` in its front matter (`{date, text}`). Never change it silently.
