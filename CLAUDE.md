# CLAUDE.md

## Layout

- `repo/` — the public code repo. Work happens here.
- `llm-wiki/` — project knowledge and state, written by the agent (file list in FRAMEWORK.md).
- `FRAMEWORK.md` (root) — the rules. `_framework/llm-wiki/` — read-only topic pages, cataloged in its `index.md`.
- `_sources/` — raw sources for research. Never modified.

Nothing private is mentioned inside `repo/`: no private structure, paths, or names.

## Binding rules (details in FRAMEWORK.md)

- Read FRAMEWORK.md once. Do NOT read all topic pages; use the reading map below.
- Progress lives only in `llm-wiki/plan.md`; events and blockers go to `llm-wiki/log.md` (append-only).
- Main agent does the work directly. Subagents only for: broad search, truly independent parallel work, or independent review of important or risky changes.
- Acceptance checks are chosen by risk (money, auth, concurrency, data loss -> stronger checks) and run in CI.
- Loops, retries and hooks always have caps on attempts, time and cost.
- Measure before claiming any token or cost saving (e.g. `/context`, `/usage`); compare cost per accepted change, rework, bugs.
- Every fixed bug gets a regression test. Invariants help but do not replace tests.
- When changing code, also read the callers and the contracts/interfaces the change touches.
- Commits: atomic, `type: subject` + long body. Commit and push only when the user asks.
- Concurrent code: simple and correct first; optimize (incl. lock-free) only when a benchmark shows the need.
- Code is idiomatic; use battle-tested libraries.

## Reading map (read only what applies)

| Situation | Read (`_framework/llm-wiki/`) |
|---|---|
| Planning a multi-agent task | agent-orchestration.md |
| Writing a skill | skill-writing.md |
| Writing a spec | spec-writing-for-agents.md |
| Context getting large | context-management.md |
| Running an autonomous loop | autonomous-loop.md |
| Picking model tiers | model-tier-selection.md |
| Writing AGENTS.md / CLAUDE.md for a repo | agents-md-best-practices.md |
| Cutting token cost | token-efficiency.md |
| Designing agent architecture | agent-architecture-patterns.md |
| Writing prompts or agent roles | prompt-engineering.md |

Everything else in `_framework/llm-wiki/` is background: read only when the topic comes up.
