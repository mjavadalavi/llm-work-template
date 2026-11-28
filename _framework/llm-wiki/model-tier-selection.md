# Model Tier Selection

## Principle
Different tasks benefit from different model capabilities. Using a high-reasoning model for simple code generation wastes money. Using a fast model for architecture planning produces poor results.

Use tiers, not version numbers — versions change; the tier split does not.

## Tiers

### Opus (deep reasoning)
- Strengths: complex reasoning, multi-step planning, architectural decisions, ambiguity resolution
- Cost: highest per token
- Use for: hard design work, review of important or risky changes, orchestration judgment

### Sonnet (balanced)
- Strengths: thorough analysis, most coding tasks, balanced speed/quality
- Cost: moderate
- Use for: most coding, code review, test design, task decomposition

### Haiku (fast)
- Strengths: high throughput, simple mechanical tasks
- Cost: low per token
- Use for: search, simple lookups, formatting, simple edits

## Assignment Matrix

| Task | Tier | Rationale |
|------|------|-----------|
| Clarifying requirements | Opus | Must resolve ambiguity, infer requirements |
| Architecture | Opus | Complex system design, multi-milestone planning |
| Review of important/risky changes | Opus | Deep analysis, catching subtle failures |
| Most implementation | Sonnet | Quality with reasonable cost |
| Review of routine changes | Sonnet | Thorough analysis, not creative work |
| Test design | Sonnet | Requires thought, not just speed |
| Broad search / lookups | Haiku | Cheap, high-volume retrieval |
| Formatting / simple edits | Haiku | Mechanical work |

## Dynamic Selection
Route by:
- Task complexity (simple fix → Haiku, new feature → Sonnet, hard design → Opus)
- Review severity (minor → Sonnet re-fix, major → Opus re-architect)

## Cost Optimization
- Use the top tier only for decisions and risky review, not bulk execution
- Persistent state (llm-wiki/) avoids re-derivation
- Measure before claiming savings (see token-efficiency.md)
