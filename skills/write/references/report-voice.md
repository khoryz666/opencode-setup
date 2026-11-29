# Report voice

Measured on the author's own final-year project report (2026, 23,346 words, 209
paragraphs, 1,281 sentences, 300 citations). The report describes a
legal-document search system, so its vocabulary is software and evaluation
terms. No AI-generated text was used. Re-measure with
`scripts/style_profile.py` on any `.odt` report. For sentences, use
`report-templates.md`.

## Numbers

- Sentences: mean 18, median 17, p10 8, p90 28. Split over ~35. The templates
  run shorter still (median 12). One clause per idea, then a full stop.
- Connectives per 23k words: `hence` 27, `however` 21, `therefore` 19,
  `overall` 3, `for example` 4. Never `Moreover`, `Thus`, `Additionally`,
  `In conclusion`.
- `first` is a sequence adverb (`was first converted`), not list numbering.
- Semicolons: once in 23k words. Em dashes: none. Contractions: two.

## Rules

- **No colons and no semicolons in prose.** Split the sentence, or write
  `such as A, B and C`. Report colons are label lead-ins (`Strengths:`) and
  metadata, never sentence punctuation.
- British spelling: `-ise`, `-isation`, `-lled` (`summarising`, `labelled`).
- Third person only. The author is `the author`; the work is `this project`,
  `the module`, `the system`, `the program`. `I` only in acknowledgements.
- Paragraph shape: claim, then mechanism or evidence, then consequence. Carry
  the consequence with `This means that`, `This allows`, `This is useful
  because`, `This is important because`.
- Sequencing: `first`, `After that`, `Next`, `Then`, `Finally`. Present tense for
  the implementation, past tense for prior studies.
- Contrast: `however`, `while`, `whereas`, `instead of`, `rather than`,
  `compared with`, `unlike`. Cause: `because`, `hence`, `therefore`. `which` and
  `where` clauses stay short.
- Keep citations beside the claim (`[cite]`, `[18]`, `(DOSM, 2026a)`), and every
  number, date, unit and term. Never round.
- Register: `predefined`, `threshold`, `candidate`, `trade-off`, `pipeline`,
  `such as`, `respectively`, `mainly`, `notably`, `meanwhile`. Remove delve,
  leverage, robust, seamless, pivotal, crucial, vital, comprehensive, holistic,
  multifaceted, landscape (metaphor), realm, tapestry, navigate, foster,
  facilitate, utilize, not only…but also, serves as, plays a vital role,
  underscores, highlights, paving the way, game-changer, cutting-edge,
  revolutionary, unprecedented, in today's world, it is important to note, it is
  worth noting, in conclusion.
- Hedges only for uncertain evidence: may, can, likely, about. Add no claims,
  examples or evidence.

## Rewrite rules

- Preserve meaning, facts, citations, figures, names, terms, paragraph order,
  headings and captions.
- Cut filler, not facts; keep length within ~15%.
- Rewrite prose only. Leave headings, table cells, captions, references, code
  and metadata.
- If a claim is unsupported or unclear, leave it and flag it.
- For group reports, ask which sections are the user's.
- Never mention AI, rewriting or "humanizing" in the report.

## ODT workflow

Standard library only; `<skill>` is this skill's directory.

1. Extract: `python3 <skill>/scripts/odt_extract.py report.odt --out report.rewrite`
   → `report.md` + `blocks.json`; original untouched.
2. Rewrite `report.md`: edit only `rewrite=yes` blocks; keep block headers,
   `{{rN}}…{{/rN}}` markers and one paragraph per line. Check the edits:
   `python3 <skill>/scripts/tells.py report.rewrite/report.md` (AI tells, banned
   connectives, semicolons, dashes, first person, sentences over 35 words); fix
   or justify each hit.
3. Apply:
   `python3 <skill>/scripts/odt_apply.py report.odt report.rewrite/report.md report.rewrite/blocks.json --out report.rewritten.odt`
   The original stays intact; a dropped marker or edited read-only block stops
   it.
4. Verify: `python3 <skill>/scripts/odt_verify.py report.odt report.rewritten.odt --pdf`
   Check citation warnings and the word-count change.
5. Report changed paragraphs, word delta, citation warnings and output path; do
   not paste the report.

Long reports: one chapter or 20 blocks at a time; apply after each batch. Every
apply rebuilds from the original plus all current Markdown edits.

Read-only: headings, <160 chars, captions, metadata, references, tables/text
boxes, code, links/footnotes/frames.

Refresh: `python3 <skill>/scripts/style_profile.py report.odt`; update this file
if the numbers move.
