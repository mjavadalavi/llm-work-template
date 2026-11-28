## Top-level structure

- ./repo is a public code repo.
- ./llm-wiki is where you gather project knowledge and state (see "Project state" below).
- ./_framework/llm-wiki is read-only framework knowledge. Catalog: `_framework/llm-wiki/index.md`.
- ./_sources are sources for inspiration and knowledge gathering.

**Remember**: Never mention things outside ./repo inside of it, unless they are publicly available, and never mention our private structure.

## Git work style

Your work will be in atomic commits (commits that don't break things and are atomic: can't be split), and with short messages like: "xxxx: yyyy" such as "chore: update README.md", but with long description as always.

Commits and pushes happen only when the user asks for them.

Project public documentation will be in ./repo/docs, and will be summaries about architecture, design decisions, how to use each feature, how to interact with this project, how it can be setup and deployed, and other things that have their place in every production-ready project's docs.

## Highest level requirements

### If project is going to have a CLI

Project must be easy to setup for beginner users, have JSONL mode for input/output on console (in non-interactive mode) while human-readable input/output on console should be default and TUI should be provided as an alternative, with wizard for config in all modes, while config could be written by hand in YAML and also done through non-interactive CLI flags. CLI commands may be well structured, but root command will be "init on first run, or main command when configured"

So CLI will have these modes:

- non-interactive
  - everything via CLI flags
  - output format in JSONL or human-friendly (default)
- interactive
  - JSONL: for GUI wrappers
  - lite: human-friendly
  - full: TUI experience (default)

### If project is going to have a library

It will be structured as the way that is idiomatic for that ecosystem/language. For example, JS/TS projects have their own structure which should not be used in Go projects.

### If project is going to have a protocol/wire format/file format

Document it well for other projects to be able to use it in even different programming languages.

## How to execute

- Read CLAUDE.md and FRAMEWORK.md. Read topic pages only via the reading map in CLAUDE.md (catalog: `_framework/llm-wiki/index.md`). You will abide by them and this document.
- Then finalize requirements
- Research if required by user, or if you need knowledge about things from "_sources".
- Then capture knowledge in llm-wiki
- Then do the architecture
- After architecture finalization, write on implementation stack and style.
- Write Plans milestone-based consisting of small steps, with clear set of deliverables and release points (with publish and versioning in mind) marked.
- Then execute.
  - user may give you new considerations during tasks. do not execute them right there. instead, put them into a backlog (llm-wiki/backlog.md), then readjust architecture and design for them, then the planning, then continue your work from where you stopped.
  - Mark your progress only in llm-wiki/plan.md.

## Project state (llm-wiki/)

Project state lives in exactly these files — no other place tracks progress:

- `requirements.md` — compact spec: needs, invariants, non-goals.
- `plan.md` — milestones + task tracker with status. The only place progress is marked.
- `decisions.md` — decision + reason + date.
- `log.md` — append-only: what happened, failed attempts, blockers, handoff notes.
- `backlog.md` — new ideas raised mid-task.
- `index.md` — catalog of the wiki.

## Agent work

- By default the main agent does the work directly.
- Use subagents only for: broad search, truly independent parallel work, or an independent review of important or risky changes.
- A normal subagent starts with a fresh context and gets only its prompt (only a "fork" shares the parent's context). Pack the prompt: task, relevant invariants, interfaces, file paths.
- Loops, retries and hooks always have a cap on attempts, time and cost.
- Before claiming a token or cost saving, measure it (for example with `/context` and `/usage`); compare cost per accepted change, rework, and bugs.

## Acceptance checks

- Chosen by risk: money, auth, concurrency, data loss -> stronger checks.
- Must run in CI.
- Every fixed bug gets a regression test. Invariants help but do not replace tests.
- Important or risky changes get an independent review; lint hooks do not replace it.

## Code style

- Concurrent code must be simple and correct first. Optimize (including lock-free) only when a benchmark shows the need.
- Code must be idiomatic to that language.
- Use battle-tested libraries and packages when possible. Not every scenario needs to reinvent the wheel, unless said by the user.

## Responses in conversation

Talk less, but effective. Remove verbs when not necessary. Short summaries suffice. Short sentences are usually better. When suitable, use arrows (or even better, unicode arrows) for shorter talk like "M1 -> done. Commit -> done" instead of "The work on Milestone M1 has been done with clear set of deliverables being successfully tested, did an atomic commit afterwards".
