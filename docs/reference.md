# citation-needed reference

Detail moved out of the [README](../README.md): the stack, overview filters, and how the skills
are built.

## Stack

| Layer | Tool | Why |
|---|---|---|
| Language / runtime | Python 3.12+, uv | Thin tool; no framework needed |
| Storage | SQLite (stdlib `sqlite3`, no ORM) + FTS5 | Corpus scale is hundreds–low-thousands of rows; auditable BM25 term matching beats an embeddings dependency at this scale |
| Details validation | pydantic | One model per artifact type mirrors `details_json`; tests assert model fields == live columns |
| HTTP | httpx | The verify gate needs SSRF-guarded resolve-before-fetch with per-redirect-hop validation |
| Parsing | PyYAML (frontmatter), stdlib `tomllib` | Artifact typing needs frontmatter; registry is TOML |
| CLI | argparse, entry point `cite` | Multi-verb, stdlib-only |
| LLM layer | Claude Code skills (`/citation-review`, `/citation-distill`, `/citation-sweep`, `/citation-triage`) | All judgment (extraction, classification, relevance) lives in the skill layer; **the CLI never calls an LLM** |
| Tests / quality | pytest, ruff, mypy | Standard gates |

## Overview filters

For deterministic readiness discovery, `cite overview --json` accepts optional exact
`--project <slug>` and `--path <stored-path>` filters. They apply before the count and 50-row
limit on each of the three readiness lists: stale, unreviewed, and current-content-unavailable.
When both are present, both must match. The top-level state, database counts, recent activity,
and open distill queue remain workspace-wide; an empty filtered list does not prove that an
unknown, missing, inactive, or ready artifact is fresh. Calls without filters retain the original
workspace-wide Overview v1 output.

The `cite overview --project/--path` filters the skills rely on are on `master`, merged from
commit [`fdb1d8f`](https://github.com/aberson/citation-needed/commit/fdb1d8f96a22a8df027f4eae707ccb141fc48bac)
(formerly pinned on the `skill-mesh-v2/overview-filters` branch). No separate branch is needed.

## How the skills are built

The four skills live in this repository under `skills/<name>/`: a host-neutral `core.md`, a
thin wrapper per host in `providers/claude.md` and `providers/codex.md`, and `skill-entry.json`
holding the description hosts list. They provide the LLM judgment and orchestration layer; the
`cite` CLI remains the sole owner of database writes, evidence verification, scoring and
breakdown output. Classification still requires isolated judge calls on every host.

Until 2026-11-16 they shipped in the [Skill Mesh](https://github.com/aberson/skill-mesh)
catalog. They are tool-specific, so they now live here as **project-local** skills: they load
only in a Claude Code or Codex session opened in this repository, not in every session.

`tools/skills_build.py` generates the committed host folders from `skills/` (Claude:
`.claude/skills/`, Codex: `.agents/skills/`). Edit `skills/`, never the generated folders:

```
uv run python tools/skills_build.py write   # regenerate .claude/skills and .agents/skills
uv run python tools/skills_build.py check   # exit 1 if a committed generated file is stale
```

`tests/test_skills_build.py` runs the same check, so a stale folder fails the test suite.
