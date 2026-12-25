# Repository context index

Last updated: 2026-12-26. Start here, after `AGENTS.md`.

## Purpose

myOS (public edition) is a personal AI operating system for coding agents on a Windows
PC: a stdlib-only Python CLI (`scripts/myos.py`), safety guards (`scripts/guard.py`), and
Markdown/JSON project cards, workflows and schemas, shipped with example data. It has no
server and no database. This repository is **public**: commit only generic content and
example data.

Do not confuse this file with the root `CONTEXT.md`, which is myOS's own Layer 1 routing
table for the projects it manages.

## Where to find

| Standard file | In this repository |
| --- | --- |
| Agent rules | `AGENTS.md`, `CLAUDE.md` (Layer 0 rules; imports `AGENTS.md`), `.junie/guidelines.md` |
| Overview and quick start | `README.md`, `docs/user-guide.md`, `docs/daily-workflow.md` |
| Architecture | `docs/architecture.md`, `docs/agents.md` |
| Rules and invariants | Hard rules in `CLAUDE.md`; `docs/security-and-guards.md`, `docs/security.md`, `config/exclusion-policy.json` |
| Decisions and pending owner approvals | `docs/DECISIONS.md` |
| Engineering status | `docs/ENGINEERING-STATUS.md` |
| Test evidence | `docs/TEST-EVIDENCE.md` |
| Environments | None: no server, database or identity provider. It runs on the user's own PC. There is no `docs/ENVIRONMENTS.md`, and no workstation or local-stack decision applies to this repository (checked 2026-12-25). |
| Handover | None recorded; `docs/ENGINEERING-STATUS.md` holds the next steps |
| Workflows | `workflows/*.md` |
| Runbooks | `docs/backup-and-recovery.md`, `docs/graphify.md`, `docs/corpus-review-guide.md`; scripts `scripts/install.ps1`, `backup.ps1`, `restore.ps1`, `uninstall.ps1` |
| Schemas and templates | `schemas/`, `templates/` |
| Example data | `engagements/`, `projects/`, `examples/` |
| Agent memory | Not kept in this public repository. |

## Verify a change

`python -m unittest discover -s tests` (stdlib only; 52 tests in throwaway temp folders).
Last recorded result is in `docs/TEST-EVIDENCE.md`; it was not re-run on 2026-12-25 or 2026-12-26.

## Current state

Stable public edition. The last code change is 011f5c9 (2026-10-15); every later commit is
docs only. No CI. Outstanding: re-run and record the unit tests; a default-branch ruleset
awaits owner approval (`docs/DECISIONS.md`).

## Development history

- 2026-10-15 eff6fa2: public edition with example data.
- 2026-10-15 011f5c9: review fixes (guard self-protection, drive-root delete regression test).
- 2026-10-15 f7137b3: MIT license.
- 2026-12-25 9264f09, 8a7c917, 31185a3: agent governance and context docs.
- 2026-12-26: self-contained context, decisions and test evidence.

## Cross-project dependencies

None at runtime: the CLI uses only the Python standard library. Optional external tools it
integrates with: an Obsidian vault (plain files), Graphify (only for owner-approved corpora),
the Orca agent workspace, Claude Code and Codex. The projects it routes to are configured by
the user in `config/myos.json`; the shipped ones are fictional examples.
