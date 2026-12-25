# myOS - instructions for Codex and other AGENTS.md agents

This is the shared instruction file; `CLAUDE.md` imports it (`@AGENTS.md`) and adds the
Layer 0 orientation and hard rules. The details live in the files referenced below. Do not
duplicate them here (corrected 2026-12-25).

1. Cold-start reading order (one order for every agent; corrected 2026-12-25): this file,
   then `CLAUDE.md` (Layer 0 orientation and hard rules), then `docs/CONTEXT.md` (repository
   index; see the File map below for status and handover), then the root `CONTEXT.md`
   (routing). After that, read only the specs the task needs.
2. Identify the project with `python scripts/myos.py route` (from the myOS folder, or with its full path).
3. Workflows are in `workflows/*.md`: save-progress, resume-project, project-status,
   context-search, executive-briefing. Follow the procedure file exactly. In Codex they are
   available as skills `$save-progress`, `$resume-project`, `$project-status`,
   `$context-search` and `$executive-briefing`.

Hard rules (same as CLAUDE.md): no invented facts, no unevidenced "passed" tests, product
repos are read-only for myOS workflows, engagements stay separate, and no vault content goes
to Graphify unless the corpus is approved by the owner.

**File map (this repository):** status in `docs/ENGINEERING-STATUS.md`, decisions and pending owner approvals in `docs/DECISIONS.md`, test evidence in `docs/TEST-EVIDENCE.md`. There is no `docs/HANDOVER.md` or `docs/BUSINESS-RULES.md`: next steps are in the status file, and rules and invariants are the hard rules in `CLAUDE.md` plus `docs/security-and-guards.md`. `docs/agent-memory/` is not kept in this public repository. Full index: `docs/CONTEXT.md`.

<!-- agent-governance:begin v1 2026-12-25 -->
## Agent rules (every AI agent: Claude, Codex, Junie, others)

Owner-approved portfolio standard, 2026-12-25. It applies to every session. Repository documents are the source of truth; chat history and per-machine memory are not.

1. **Read first.** Read this file, then `docs/CONTEXT.md` (the index), `docs/ENGINEERING-STATUS.md` and `docs/HANDOVER.md`. After that, read only the specs the task needs.
2. **Check state.** Run `git status`, `git branch --show-current`, `git worktree list` and `git fetch` before you change anything. Uncommitted changes you did not make belong to someone else, so never stash, reset, revert or commit them.
3. **Isolate concurrent work.** If the checkout is dirty, on another task's branch, or in use by another agent, work in your own worktree: `git worktree add ../worktrees/<task> -b <branch> origin/<default>`. Use one task per branch.
4. **Respect decisions.** `docs/DECISIONS.md` and `docs/BUSINESS-RULES.md` bind you. To change one, add a new dated entry with the owner's approval. Never diverge silently.
5. **Show evidence.** Run the tests that cover your change and report the command and its result. Do not claim "done" without evidence. Say what you did not verify.
6. **Leave context behind.** Before you finish:
   - Update `docs/ENGINEERING-STATUS.md`: what changed, branch and commit, tests, next step, blockers.
   - Update `docs/HANDOVER.md`.
   - Record new decisions in `docs/DECISIONS.md`.
   - Put durable facts in `docs/agent-memory/` and list them in its `MEMORY.md`. Never put them in `~/.claude` or `~/.codex`.
7. **Never act without the owner's explicit authorization in this session:** deploy; restart services, servers or apps; change production data or configuration; rotate credentials; force-push or rewrite history; delete branches or worktrees; merge to the default branch.
8. **Confidentiality.** Never commit secrets, tokens, passwords, credentialed connection strings, customer or employee records, personal data, or transcripts. Private repositories follow the same rule. Credentials live in gitignored `.env` files or the owner's vault; documents name the variable, never the value.
<!-- agent-governance:end -->
