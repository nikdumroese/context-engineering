# context-engineering

Practical patterns for building token-efficient, well-structured `CLAUDE.md` files and context layers for AI agent workflows.

Most `CLAUDE.md` files are either too thin to be useful or too fat to be efficient. This repo addresses both problems: a fill-in-the-blanks template that enforces the right structure from the start, a routing pattern that makes context loading proportional to the task, and a skill that audits and rewrites existing files.

---

## What's here

### `templates/`

**`CLAUDE.md`** — A complete template with all sections filled with placeholders. Covers context topology (static vs fluid tracks), routing table, model cascade, token budgets, output length limits, and session hygiene. Replace the bracketed values with your repo's specifics.

**`_tree.md`** — A context tree template. Maps your repo's knowledge chunks so the agent routes to the right one without scanning directories. Keep it under 200 tokens — it loads every session.

### `docs/`

**`routing-system.md`** — Deep dive into the routing table pattern: how to classify tasks before loading context, when to route via a retrieval skill vs loading files directly, decision tree, anti-patterns, and a worked example.

### `skills/context-optimizer/`

**`SKILL.md`** — A skill that audits any `CLAUDE.md` and rewrites it. Runs a 10-axis diagnostic (length, routing, model cascade, token budgets, duplication, preamble, conditionals, session hygiene, _tree.md), scores each axis 0–3, presents a summary, and applies fixes after confirmation.

---

## Quick start

1. Copy `templates/CLAUDE.md` to your repo root and fill in the placeholders.
2. Copy `templates/_tree.md` and map your repo's directory structure into it.
3. Read `docs/routing-system.md` to design your routing table.
4. Install the `context-optimizer` skill to audit existing files: drop `skills/context-optimizer/SKILL.md` into your agent's skills directory.

---

## The core idea

**Classify the task first. Load only what that task class needs.**

Without a routing table, the agent loads all available context on every prompt — token-expensive and noise-prone. With routing, cost becomes proportional to the task, not the repo size. A lookup costs ~300 tokens. A full document generation costs ~6k. Everything in between scales accordingly.

The template enforces two context tracks with different freshness semantics:

- **Static track** — loaded once per session. Repo structure, identity, domain rules. Treat as immutable mid-session.
- **Fluid track** — injected each turn. Current task state, scratchpad, active headline. Delivered via a `UserPromptSubmit` hook or read explicitly at turn start.

---

## Compatibility

The patterns here are agent-harness agnostic. The `SKILL.md` format follows the [Agent Skills standard](https://agentskills.io/specification) and works with Claude Code, pi, and any harness that supports `.skill` files or SKILL.md discovery.
