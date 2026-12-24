# citation-needed

**A toolkit for people who write instructions for AI coding agents (skills, rules, `CLAUDE.md`
files, memories, plans): it pulls out each design choice in one of those files, looks for research
or recorded evidence behind it, and gives the file an evidence score from 0 to 100, without ever
editing the file it reviews.**

Every verified citation is kept in a local SQLite corpus, so later reviews reuse it. "No
literature found" is recorded as a finding, not hidden. The `cite` command line does the
mechanical work and never calls an LLM; the judgment steps (extracting choices, classifying them)
run as Claude Code or Codex skills.

## Example

The recorded end-to-end review in [docs/smoke-review-1.md](docs/smoke-review-1.md) (2026-08-09)
checked a rule file on how agents should hand work to sub-agents. Calibration passed first (good
anchor 95.0, garbage anchor 0.0). The review extracted two design choices, and three independent
model judgments classified both as evidence-backed: each cites a local measured investigation,
and one also carries a fetched and verified external source.
Corpus searches that found nothing were kept as a real absence. The composite was 100/100
(`strong`), and the reviewed file was not modified.

The mechanical half runs without any model. Real output from a fresh database with the tracked
seed corpus:

```console
$ cite init-db --db c.db
Initialized new database at c.db (schema v2).

$ cite seed import --db c.db
Seed import: 4 processed, 4 new, 0 existing.

$ cite corpus-search "long context" --db c.db
1 corpus hit(s) (bm25: lower = better):
  [1] bm25=-2.179  10.48550/arxiv.2307.03172  Lost in the Middle: How Language Models Use Long Contexts
```

## Why trust the score

- **Citations cannot be made up.** A citation enters the database only through one writer that
  requires a resolution record from the actual API response or fetch; open-web quotes are checked
  by exact substring match against the fetched text, never by a model reading the page. On any
  failure, nothing is written.
- **A calibration gate comes first.** No real review runs until a frozen known-good file scores
  at least 65 and a deliberately bad file at most 35 (margin at least 40), through the same code
  path, on a throwaway database. The thresholds are never loosened to make a run pass.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/pipeline-dark.svg">
  <img alt="The Citation Needed review pipeline. SCAN: cite scan types 5 artifact kinds; cite calibrate check requires good at least 65 and garbage at most 35; cite review open freezes the content hash and git sha. EXTRACT then CITE (skill layer): extract choices whose keys survive a rewrite; preview existing corpus hits via FTS5 before spending a live API call; fall through to live resolve (Semantic Scholar then OpenAlex) for gaps. CLASSIFY (skill layer): at least 3 independent judge votes, one label per call; majority to classification, ties escalate k to 5 then 7. VERIFY then COMMIT (CLI): the verify gate re-verifies everything because the payload carries no evidence; on pass, a 0-100 composite in four bands where 70 or more is strong, then the breakdown doc plus database rows with zero edits to the target; on fail, nothing is written, because one failure rejects the whole payload." src="assets/pipeline-light.svg">
</picture>

## Install and run

Python 3.12+ and [uv](https://docs.astral.sh/uv/).

```powershell
git clone https://github.com/aberson/citation-needed
cd citation-needed
uv sync
uv run cite init-db          # create the database (7 tables + FTS5 corpus index)
uv run cite seed import      # optional: import the tracked CC0 seed corpus
uv run cite status
```

A real review also needs live web access (Semantic Scholar, Crossref and OpenAlex are called
directly) and Claude Code or Codex opened in this repository, where the four skills load. Run
`/citation-review <path> --calibrate` once to pass the calibration gate, then
`/citation-review <path>`. Optional: a free [OpenAlex](https://openalex.org/) key in
`CITATION_NEEDED_OPENALEX_KEY` enables the OpenAlex fallback tier (Semantic Scholar and Crossref
work without a key).

Back up the corpus by copying `data/citation.db`: it is built from live search and review
judgment, so it cannot be rebuilt from the schema. `cite status` checkpoints the database first
so the copy is consistent.

## Status

- **Works today:** the `cite` command line (database and migrations, discovery and typing of five
  kinds of agent-instruction files, corpus search, live citation lookup, the verification gate,
  scoring, breakdown documents, the calibration gate) and the four skills below. One full
  calibrated review has been run end to end on a real file (the example above).
- **Not yet validated:** the score has been calibrated against one good and one bad anchor and
  used on one real review, which is not enough to show it ranks files reliably in general. A
  reader's check of a breakdown against its target, and a triage session over a project-wide
  sweep, have not been done yet. Export of review results for an external dashboard is built but
  tested only on synthetic data.
- **By design:** whenever the corpus grows, calibration must be re-run before the next review,
  and `cite review open` refuses until it is.
- **Known issues** (open on GitHub): seed import marks records as verified without re-checking
  them (#16); a review has no overall time limit across many citation lookups (#14).

## The four use cases

| Use case | Skill | What it does |
|---|---|---|
| Review one target | `/citation-review <path>` | Extract → cite → classify → score → breakdown doc + DB rows |
| Distill one target | `/citation-distill <path>` | Trim/rewrite proposals where every cut is justified by a citation or a documented absence — proposals only, never edits |
| Project-wide rigor pass | `/citation-sweep <project>` | Enumerate LLM-facing files, cluster near-duplicate choices, batch-review, rank a backlog |
| Backlog triage | `/citation-triage` | Walk the queue with you; record keep / cut / rewrite per item |

The skills are project-local: they load only in a Claude Code or Codex session opened in this
repository. Artifact paths stay relative to the workspace that holds this checkout. How they are
built, the stack, and the `cite overview` filters are in [docs/reference.md](docs/reference.md).
What the score means is in the [interpretation guide](docs/interpretation-guide.md).

## Key design decisions

- **Zero-touch reviews.** Reviewed targets gain zero bytes — no inline pointer lines. Output is
  a central breakdown doc (`breakdowns/<project>/<artifact-slug>.md`, gitignored) plus DB rows.
- **Two-layer split.** The CLI is deterministic and testable and never calls an LLM; extraction,
  classification, and relevance judgment run in the skill layer where the harness provides the
  model.
- **Anti-fabrication by construction.** `insert_citation()` is the only writer; a NOT NULL
  resolution record is captured from the actual fetch/API response; open-web quotes are verified
  by deterministic substring match against the raw fetched text (never an LLM judging the page);
  the fetch seam carries an SSRF guard. On any failure, nothing is inserted.
- **Calibration is a hard gate.** No real review runs until a frozen known-good anchor and a
  synthetic garbage anchor separate (≥65 / ≤35, margin ≥40, shape assertions) through the
  production path on a throwaway DB. Thresholds are never loosened to make a run pass.
- **Choice identity is semantic.** Choices are keyed by a stable `choice_key` that re-reviews
  reuse even when wording changes; removed choices are marked, never deleted, so their citations
  remain corpus assets.
- **Licensing-aware corpus.** Semantic Scholar results are used live-only (its dataset license
  forbids redistribution); the tracked seed corpus draws from Crossref (no abstracts) + OpenAlex
  (CC0) only, with per-source terms documented in `seed/PROVENANCE.md`. Code is MIT.

## Project structure

```
citation-needed/
├── schema.sql                    # canonical DDL (new DBs only)
├── migrations/                   # numbered migrations from v0.1
├── prompts/                      # versioned LLM prompt templates (calibration-fingerprinted)
├── src/citation_needed/          # cli, db, models, discover, corpus, resolve, verify,
│                                 # review, breakdown, distill, calibrate
├── skills/                       # source of the four skills (core + per-host wrappers)
├── tools/skills_build.py         # generates .claude/skills and .agents/skills from skills/
├── fixtures/calibration/         # frozen good anchor + SYNTHETIC garbage anchor
├── seed/                         # tracked CC0 seed corpus + PROVENANCE.md
├── docs/
│   ├── interpretation-guide.md   # v1 score semantics (versioned)
│   ├── plans/master_plan.md      # design and build plan
│   └── research/                 # the ten early design investigations
├── data/                         # GITIGNORED — citation.db (the compounding corpus)
├── breakdowns/                   # GITIGNORED — review output, one doc per artifact
└── tests/
```

## Development

```powershell
uv run pytest
uv run ruff check .
uv run mypy src
```

## License

[MIT](LICENSE). The seed corpus ships under the per-source terms documented in
`seed/PROVENANCE.md` (CC0-safe sources only).
