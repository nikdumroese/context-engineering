# [Repo Name] — CLAUDE.md

You work in `~/path/to/repo` — [one-line description: what the repo contains, who uses it, what Claude's role is here].

---

## Context Topology

Two tracks with different freshness semantics. Never mix until generating output.

### Static Track — load once per session, treat as immutable
| File | Tokens | Condition |
|------|--------|-----------|
| _tree.md | ~200 | always |
| [identity-or-summary-file] | ~300 | always |
| [domain-A-rules] | ~250 | only for [domain-A] tasks |
| [domain-B-rules] | ~200 | only for [domain-B] tasks |

If a static file is modified mid-session, note it in `_scratchpad.md` L0. Re-read on next session start only.

### Fluid Track — injected each turn
| File | Condition |
|------|-----------|
| _headline.md | always |
| _state.md | when headline shows active task |
| _scratchpad.md L0 | when L0 has content |

Do not manually read fluid files — deliver via a `UserPromptSubmit` hook, or read explicitly at turn start if no hook is set up.

---

## Core Constraints

- Classify task before loading any context — set token budget first
- Never load files "just in case" — extraneous context harms reasoning
- Never do recursive directory scans
- Read before editing: grep for callers before changing a function

---

## Routing

| Task type | Load from |
|-----------|-----------|
| [domain-A] queries | [dir-A/] via [retrieval-skill-name] |
| [domain-B] queries | [dir-B/] via [retrieval-skill-name] |
| Code edits | _snippets/, _rules/code.md |
| Data / SQL | scripts/ index only |
| Catch-all | context/ |

---

## Model Cascade

- Haiku: retrieval, classification, grading, rule lookups, simple reformatting
- Sonnet: writing, analysis, code, multi-step reasoning **(DEFAULT)**
- Extended thinking: complex strategy, multi-document synthesis, contradiction resolution, anything that fails on Sonnet

---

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

---

## Output Rules

- NO preamble, pleasantries, or filler. Start with deliverable, end when complete.
- NO explaining what you're about to do or summarising what you did.
- For existing files: ALWAYS use targeted string replacement, never full rewrites.
- Telegraphic style for scratchpad/planning. Full grammar only for deliverables.

---

## Session Wrapup

Run after any task that loaded context chunks (_rules/, _summaries/, domain dirs, or source files):
1. Update access metadata for touched chunks (if `_memory-scores.json` exists)
2. Write current task + key decisions to `_state.md`
3. Fold `_scratchpad.md` L0 → L1
Skip for pure conversation with zero file reads.

---

## _state.md Rules

Prune at every wrapup — it is a working surface, not permanent storage.

- **Key decisions**: behavioural prefs → memory files; project decisions → `_plans/`; repo facts → keep in `## Discovered facts` permanently
- **Open items**: resolved → remove; stale 2+ sessions → `_plans/`; still active → leave
- **Session summary**: replace each session, never accumulate

---

## Scratchpad (_scratchpad.md)

Within-session working memory only — two layers.

- **L0 (current turn)**: intermediate findings mid-task. Clear by folding into L1 at turn end. Never let L0 persist across turns.
- **L1 (last 5 turns)**: rolling window, ≤20 tokens/entry. Drop oldest when full. Distill to `_state.md` at session end, then clear.
