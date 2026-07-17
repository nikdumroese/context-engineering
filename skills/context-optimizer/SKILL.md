---
model: sonnet
name: context-optimizer
allowed-tools: [Read, Write, Edit, Glob, Grep]
description: >
  Use this skill when the user wants to optimise, rewrite, or audit a CLAUDE.md file.
  Triggers on: "optimise my CLAUDE.md", "my CLAUDE.md is too long", "improve my context file",
  "add routing to my CLAUDE.md", "it loads too much context", or any direct request to improve
  a CLAUDE.md. Workflow skill — user-invocable only.
---

# CLAUDE.md Optimizer

**GOAL: Diagnose and rewrite a CLAUDE.md to reduce token cost, add conditional context loading, and apply the static/fluid routing pattern.**

---

## Entry

1. Ask the user: "What's the path to the CLAUDE.md you want to optimise?" — unless a path was already given or the cwd contains one.
2. Read the file. Count lines and estimate tokens (~4 chars/token).
3. Run the **Diagnostic Checklist** below.
4. Present the diagnostic summary — compact list of issues found, scored by impact.
5. Ask: "Proceed with full optimisation?" before writing anything.
6. Apply fixes and output to the same path, or a new path if the user prefers (ask).

---

## Diagnostic Checklist

Score each axis 0–3 (0 = fine, 3 = critical). Report as `[X/30] — N critical, M moderate`.

| Axis | What to check | Score |
|------|---------------|-------|
| **Length** | File >150 lines? Heavy prose where rules would do? | 0–3 |
| **Routing** | No routing table? All context loaded regardless of task? | 0–3 |
| **Model cascade** | No model selection logic? Defaults to heaviest for all tasks? | 0–3 |
| **Context topology** | No static/fluid distinction? Files read on every turn? | 0–3 |
| **Token budgets** | No per-task-class limits? No output length caps? | 0–3 |
| **Duplication** | Same concept stated 2+ times? Synonym instructions? | 0–3 |
| **Preamble** | "You are a helpful, friendly…" opener? Hedge phrases? | 0–3 |
| **Conditionals** | Files loaded unconditionally rather than conditionally? | 0–3 |
| **Session hygiene** | No wrapup rules? No _state.md or scratchpad management? | 0–3 |
| **_tree.md** | Repo structure described inline rather than via _tree.md? | 0–3 |

---

## Optimisation Playbook

Apply fixes in this order (highest-impact first):

### 1. Split context into static and fluid tracks

Replace unconditional file loads with a two-track table. If no hook system exists, note that fluid track files should be read manually at turn start.

```markdown
## Context Topology

### Static Track — load once per session, treat as immutable
| File | Tokens | Condition |
|------|--------|-----------|
| _tree.md | ~200 | always |
| [identity-file] | ~300 | always |
| [domain-rules] | ~250 | only for [domain-type] tasks |

### Fluid Track — injected each turn (hook or manual read)
| File | Condition |
|------|-----------|
| _headline.md | always |
| _state.md | when active task exists |
| _scratchpad.md L0 | when L0 has content |
```

### 2. Add a routing table

Map task types to specific context sources. Never load everything for every task. See `routing-system.md` for the full pattern.

```markdown
## Routing
| Task type | Load from |
|-----------|-----------|
| [domain-A] queries | [dir-A/] via [retrieval-skill] |
| [domain-B] queries | [dir-B/] via [retrieval-skill] |
| Code edits | _snippets/, _rules/code.md |
| Data / SQL | scripts/ index only |
| Catch-all | context/ |
```

### 3. Add model cascade

```markdown
## Model Cascade
- Haiku: retrieval, classification, grading, rule lookups, reformatting
- Sonnet: writing, analysis, code, multi-step reasoning (DEFAULT)
- Extended thinking: complex strategy, multi-document synthesis, contradiction resolution
```

### 4. Add token budgets

```markdown
## Token Budgets
| Task class | Budget |
|------------|--------|
| Lookup / single fact | 500 tok |
| Code edit (targeted) | 2k tok |
| Analysis / multi-file | 4k tok |
| Full document generation | 6k tok |
| Cross-repo / architectural | 8k tok |

## Output Length Limits
Lookup: 200 tok. Code edit: 500. Doc section: 600. Full doc: 1,500. Analysis: 2,000.
```

### 5. Compress prose rules

For each prose paragraph in the original:
- Strip pleasantries and hedge phrases ("Please keep in mind that…", "It's important to note that…")
- Convert to a table row or one-line bullet
- Remove instructions that restate Claude's default behaviour (politeness, not making things up)
- Deduplicate synonym instructions — keep the sharpest phrasing, drop the rest

### 6. Extract repo structure to _tree.md

If the CLAUDE.md describes the repo layout inline:
- Create `_tree.md` using the template in `CLAUDE.md` in this folder as reference
- Replace the inline description with: `Load _tree.md via static track at session start`
- See `_tree.md` in this folder for the format

### 7. Add session wrapup rules

```markdown
## Session Wrapup
Run after any task that loaded context chunks:
1. Update access metadata for touched chunks
2. Write current task + key decisions to _state.md
3. Fold _scratchpad.md L0 → L1
Skip for pure conversation with zero file reads.
```

---

## Output Format

After writing the optimised file, print:

```
Optimised CLAUDE.md
---
Before: X lines / ~Y tokens
After:  X lines / ~Y tokens
Reduction: Z%

Issues fixed:
- [one line per fix applied]

Skipped:
- [anything not changed and why]
```

---

## Reference Files (this folder)

- `CLAUDE.md` — complete optimised CLAUDE.md template (fill-in-the-blanks)
- `_tree.md` — _tree.md template showing chunk-ID format
- `routing-system.md` — routing pattern deep-dive, decision tree, anti-patterns, worked example
