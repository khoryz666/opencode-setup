---
name: write-docs
description: >-
  Short, plain, purpose-first docs and copy, plus long-form reports and academic
  prose. Use for READMEs, changelogs, plans, PR bodies, release notes, page text,
  "shorten/simplify/align these docs", or "humanize", "sound like me", "rewrite
  in my voice", "remove AI tells" and .odt reports.
---

# write-docs

## Style
- Short sentences, plain words. Cut what the reader won't use.
- Purpose first: what it is for → how to use → how to build/change.
- Follow the repo's format; no author names, hashes, history or AI attribution.
- Diagrams must stand alone.

## Reports and academic prose

Long-form reports, theses and academic prose use the author's measured voice,
not the short-docs style above. Read `references/report-voice.md`, then fill the
matching section of `references/report-templates.md` for each paragraph. Both
are split by function, so load one section, not the file.

For `.odt`, run the extract → edit → apply loop in `report-voice.md`; the
scripts are `scripts/odt_*.py`, `scripts/tells.py`, `scripts/style_profile.py`.

## Decisions
For a choice for the owner:

```markdown
**Decide:** the question
- Pick one: A) ... B) ...
- Either way: shared steps
```

## Keep docs aligned
One fact, one home: a plan owns *when*, a guide owns *how*, the README owns
*commands*. For every number, feature, status and process claim, find its
backing: code, a recorded result, a commit, or a rerunnable command. Remove
claims nothing backs. `python3 <skill>/scripts/facts.py results/ README.md report.odt`
lists numbers no backing file contains (roundings count). When one doc changes, re-check every doc that repeats the
fact. Back up `.odt`/`.docx` before editing and preserve fields and citations.

## Keep docs DRY
Each fact lives once; other docs link to it. Merge duplicates and delete extras.
`python3 <skill>/scripts/repeats.py DOC...` finds sentences stated twice
(.md, .txt, .odt).
