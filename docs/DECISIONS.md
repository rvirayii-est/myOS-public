# Decisions

| Date | Decision | Commit |
| --- | --- | --- |
| 2026-10-15 | Ship a public edition with fictional example data only (Acme, Globex, Lumen Ledger, OrbitQueue). No real engagements, notes or hosts. | eff6fa2 |
| 2026-10-15 | License under MIT. | f7137b3 |
| 2026-12-25 | Adopt the agent governance rules in `AGENTS.md`. No `docs/agent-memory/` and no handover file in this public repository. | 9264f09 |

## Pending owner approvals
| Item | What | Why |
| --- | --- | --- |
| Default-branch ruleset [E9, F5] | Add a GitHub ruleset on `main` that blocks only deletion and non-fast-forward (force) pushes, with no review or check requirement. | The repository is public and has no branch protection. Fast-forward pushes keep working; force-push is already forbidden by the agent rules. |
