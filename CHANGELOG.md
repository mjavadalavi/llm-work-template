# Changelog

## 2.0.0 (2026-11-28)

Framework rework: less required reading, one place for progress, direct work by default.

### Added
- CLAUDE.md (repo root): one-paragraph layout, short binding rules, reading map into topic pages.
- _framework/llm-wiki/index.md: catalog of all topic pages, each marked RULE or REFERENCE.
- CHANGELOG.md.

### Changed
- FRAMEWORK.md: read topic pages only via the reading map; not all 15 up front.
- FRAMEWORK.md: project state lives only in llm-wiki/ files — requirements.md, plan.md (the only progress tracker), decisions.md, log.md, backlog.md, index.md.
- FRAMEWORK.md: agent work default is direct work by the main agent; subagents only for broad search, truly independent parallel work, or independent review of important/risky changes.
- FRAMEWORK.md: acceptance checks chosen by risk (money, auth, concurrency, data loss) and run in CI; loops, retries and hooks capped on attempts, time and cost; measure before claiming cost savings; commits and pushes only when the user asks.
- FRAMEWORK.md: code style — concurrent code simple and correct first; optimize (including lock-free) only when a benchmark shows the need. The old lock-free-as-possible wording is gone.
- agent-orchestration.md, agile-multi-agent.md, agent-architecture-patterns.md: "orchestrator never implements / delegate everything" replaced by the direct-work default.
- model-tier-selection.md, token-efficiency.md: model names replaced by tiers (Haiku / Sonnet / Opus), no invented version numbers.
- caveman-encoding.md: kept as an optional idea for specs read many times; unsourced 75%-savings claims removed; notes that output tokens are a tiny share of cost.
- context-management.md, token-efficiency.md: "only read the files you change" replaced by "also read the callers and the contracts/interfaces the change touches".

### Fixed
- Wrong claim that subagents inherit the parent's context: a normal subagent starts with a fresh context and gets only its prompt; only a "fork" shares the parent's context.
- "an invariant makes the bug impossible to repeat" replaced by: every fixed bug gets a regression test; invariants help but do not replace tests.
- Wrong source citation for the Ralph loop removed (correct source could not be verified here).
- Dead references removed: _sources files and repo paths that do not exist in this repo.
- Unverified statistics marked "(unverified)" or their numbers removed.

### Kept
- llm-wiki/log.md as append-only log (failed experiments, blockers, handoff notes).
- Requirements/spec kept, just made compact.
- Independent review for important or risky changes.
- CLI / library / protocol requirements (product decisions).
- All topic pages (an unread page costs nothing); only "must read all" removed.
- No /clear-after-milestone rule added.
