# `rasa.module.scheduler` — content

What this module ships and where it installs. This file is author-time
documentation (not installed into consumer projects).

## The one-liner

The **schedule-generation engine**: a stateless computation that consumes
constraints (availability, durations, resources, recurrence, blackout) and
**produces** a concrete, conflict-free set of slots/assignments. It owns no
record and keeps no ledger — the slots it produces are stored by the
sibling `rasa.module.schedule`. **Schedule = records, scheduler = the
engine.**

## What installs where

| Source | Installs to | Policy | What it is |
|---|---|---|---|
| `content/scheduler-rules.md` | `.claude/scheduler-rules.md` | file-replace | The spine — the engine contract (inputs → output), recurrence grammar, conflict + assignment rules, the account spine. Element-owned; refreshed on upgrade. |
| `seed/scheduler-gate.md.template` | `.claude/scheduler-gate.md` | skip-if-exists | **The seam** — the project's resource model + hard constraints. Project-owned; generation hard-stops until filled. |
| `seed/rasa.lock.json.template` | `.claude/rasa.lock.json` | init-only-with-sha | Connection-Contract lockfile, SHA-stamped at init. |

There is **no live-ledger seed** here — scheduler is a stateless engine.
The records it produces live in `rasa.module.schedule`, not in this module.

## What is NOT here yet

The `/generate-schedule`, `/reschedule`, `/check-conflicts` **skills** — and
the engine implementation behind them — are the build phase. See
[`BUILD_PLAN.md`](BUILD_PLAN.md) for their contracts and the
extract-after-proof gate that holds them until a real consumer declares the
module.

## The shape

Toolkit module, `requires.parent_kind: [domain, orchestrator]`. Pure
computation — no owned record, no kernel engine. Scheduler is the **one
genuine portable-engine candidate** of the six business-ops modules, but it
has zero declared pull today, so v0.1.0 is a shell + engine spec only.
Whether it graduates to a `domain` or stays a `module` is gated on the first
real consumer (field-consulting scheduling / `orchestrator.soccer.club`).
Cross-refs to `module.schedule`, `module.jobs`, `module.leads`, and
`module.contracts` are all soft (present-if-mounted).

## See also

- [`BUILD_PLAN.md`](BUILD_PLAN.md) — the full engine spec + build plan.
- `content/scheduler-rules.md` — the installed spine.
- `elements/module-notes/` — the shell precedent (v0.1.0 shipped exactly
  this way: spine + spec + seam, skills deferred).
- Canon `ELEMENT_CONTRACT.md` §7 — install policies; Spec §6 — the `module`
  kind.
