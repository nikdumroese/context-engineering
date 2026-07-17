# Routing System Pattern

## What it is

A routing table in CLAUDE.md that maps task types to specific context sources.

Without routing, Claude loads all available context on every prompt — token-expensive and noise-prone. With routing, only the context relevant to the current task is loaded. Per-turn cost becomes proportional to the task, not the full repo size.

---

## Core principle

**Classify the task first. Load only what that task class needs.**

This is the single highest-impact change to make to an unoptimised CLAUDE.md.

---

## Routing table format

```markdown
## Routing
| Task type | Load from |
|-----------|-----------|
| [domain queries] | [skill or dir] |
| [code tasks] | _snippets/, _rules/code.md |
| [data/SQL tasks] | scripts/ index |
| [catch-all] | context/ |
```

Keep it short — 4–8 rows max. If routing logic is complex, push it into a retrieval skill.

---

## Domain dirs → retrieval skill routing

When domain dirs contain many chunks, route via a retrieval skill rather than loading files directly. The skill reads `_tree.md`, identifies the relevant chunk ID, and loads only that chunk.

```markdown
## Routing
All domain dirs (campaigns/ brand/ analytics/) → [retrieval-skill-name]. context/ = catch-all.
```

This keeps CLAUDE.md routing rules at one line per domain and delegates lookup logic to the skill.

---

## Routing decision tree

```
Lookup / classification / grading?
  → Haiku + relevant index chunk only

Domain-specific task (content, analysis, code)?
  → Match routing table → load via designated skill or dir

Code edit?
  → Read target file + grep for callers only. No domain context unless needed.

Document generation (>500 tokens output)?
  → Skeleton first → load sections on demand as you expand each heading

None of the above?
  → context/ catch-all + Sonnet
```

---

## Static vs. fluid routing

Not all context routing happens at task-classification time. Some context should be loaded once and trusted for the session; some should refresh every turn.

| Track | When loaded | Freshness | Examples |
|-------|-------------|-----------|---------|
| **Static** | Once at session start | Immutable (re-read next session if changed) | _tree.md, identity docs, rules files |
| **Fluid** | Every turn | Always current | _headline.md, _state.md, _scratchpad.md L0 |

The **static track** is where routing decisions are made from — `_tree.md` tells you what exists; static rules tell you how to behave.

The **fluid track** tells you what is happening *right now* — current task, working notes, injected context.

Mixing them (re-reading static files every turn, or treating fluid state as stable across turns) is a common source of wasted tokens and stale context errors.

---

## Anti-patterns to avoid

| Anti-pattern | Cost | Fix |
|---|---|---|
| Loading all `_rules/`, `_summaries/`, `_abstracts/` every prompt | High token cost, noise | Route to specific chunks only |
| Reading full repo tree to find one file | Unnecessary scan | Use `_tree.md` chunk IDs |
| Loading context files "just in case" | Token waste + diluted reasoning | Classify task first, load to match |
| Treating all tasks as the same budget class | Over- or under-provisioning | Use the token budget table |
| Inline repo map in CLAUDE.md | Inflates every prompt load | Extract to `_tree.md` |

---

## Worked example

**Before (unoptimised):**
```markdown
## Context
Load the following files at the start of each session:
- rules/writing.md
- rules/brand.md
- rules/analytics.md
- rules/code-style.md
- summaries/q2-campaigns.md
- summaries/brand-voice.md
- summaries/product-positioning.md
```
Cost: ~2,000 tokens on every single prompt, regardless of what was asked.

**After (optimised):**
```markdown
## Context Topology

### Static Track — load once
| File | Tokens | Condition |
|------|--------|-----------|
| _tree.md | ~200 | always |
| rules/brand.md | ~300 | only for brand/content tasks |
| rules/code-style.md | ~200 | only for code tasks |

### Fluid Track — each turn
| File | Condition |
|------|-----------|
| _headline.md | always |

## Routing
| Task type | Load from |
|-----------|-----------|
| Brand / content | rules/brand.md + relevant _summaries/ chunk |
| Analytics | rules/analytics.md + scripts/ index |
| Code | rules/code-style.md only |
| Catch-all | context/ |
```
Cost: ~200–500 tokens per prompt for the static track. Domain context only when the task needs it.
