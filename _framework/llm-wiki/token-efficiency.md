# Token Efficiency

## Problem
LLM agent systems consume tokens on every roundtrip. Costs compound with: verbose prompts, redundant context, unnecessary roundtrips, unfiltered command output.

## Strategies

### 1. Caveman Encoding
Compressed language for spec/plan docs. Drop articles, filler, aux verbs. Use symbols. Output tokens are a tiny share of cost, so this saves little — use only for specs read many times. See [caveman-encoding](caveman-encoding.md).

### 2. Command Output Filtering
RTK proxy: intercepts CLI commands, filters output before it reaches LLM context. Flag-aware: default = aggressive compression, verbose flags = pass-through. Large savings claimed by the tool (unverified).
See [rtk-proxy](rtk-proxy.md).

### 3. Minimal Context Packing
Each agent gets only what it needs:
- Specific task description
- Relevant invariants
- Contracts/interfaces the change touches (plus callers)
- File paths it modifies
- Prior review/test feedback

Never dump entire codebase or all docs.

### 4. Model Tier Selection
| Task | Tier | Why |
|------|------|-----|
| Hard design, review of risky changes | Opus | Quality > cost |
| Most coding, review, test design | Sonnet | Balanced |
| Search, simple lookups, mechanical edits | Haiku | Throughput > depth |

See [model-tier-selection](model-tier-selection.md).

### 5. Reduce Roundtrips
- Give agents everything they need in one shot
- Use structured output formats (pipe tables, §X.n addressing)
- Pre-compute cross-references (don't make agent search)
- Batch independent operations

### 6. Persistent State Over Re-derivation
- requirements.md / plan.md survive context resets
- llm-wiki accumulates knowledge
- log.md prevents repeated work
- Pattern consolidation avoids repeated mistakes

### 7. Early Termination
- ComposedPhases with break conditions
- Stop iterating when quality gate passes
- Don't re-review code that already passed

## Metrics
- Measure with `/context` and `/usage` before claiming any saving.
- Compare cost per accepted change, rework, and bugs — not raw token counts.
- Context packing: O(task-relevant) not O(everything)

## Sources
- RTK (rtk-ai/rtk): command proxy architecture
- Cavekit (caveman encoding)
- General LLM optimization patterns
