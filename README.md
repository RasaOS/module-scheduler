# Rasa · Module · Scheduler

**Canonical name:** `rasa.module.scheduler`
**Repo / folder:** `module-scheduler`
**Kind:** `module` (canon Spec §6)
**Contract:** Element Contract v1.3.0
**Version:** 0.1.0 (initial shell)
**Status:** v0.1.0 shell — spine + engine spec + adapter seam. Engine
implementation + skills deferred to a build phase (extract-after-proof).

## What this is

The **schedule-generation engine**: a stateless computation that consumes
constraints — availability windows, durations, resources, recurrence rules,
blackout/conflict constraints, and the account it schedules *for* — and
**produces** a concrete, conflict-free set of slots/assignments.

Scheduler owns **no record** and keeps **no live ledger**. It is an engine,
not a store. The slots it produces are handed to the sibling
**`rasa.module.schedule`**, which owns the schedule *records*. Hold the
split crisp:

> **schedule = records (a live ledger), scheduler = the generation engine
> (stateless).**

## What it ships (v0.1.0)

- **`content/scheduler-rules.md`** — the spine (installs to
  `.claude/scheduler-rules.md`, Element-owned): the engine contract
  (inputs → output), the recurrence grammar (one-off / daily / weekly /
  interval / RRULE-lite — an explicit RFC-5545 subset), the conflict/overlap
  rules, and the resource-assignment rules.
- **`seed/scheduler-gate.md.template`** — the adapter seam (installs to
  `.claude/scheduler-gate.md`, **project-owned**, skip-if-exists): the
  project's resource model (people / rooms / fields / equipment) + its hard
  constraints. Generation hard-stops until the resource model is filled.
- **`seed/rasa.lock.json.template`** — the Connection-Contract lockfile,
  SHA-stamped at init.
- `content/README.md` + `content/BUILD_PLAN.md` — author-time docs (the
  spec + build plan); not installed into consumer projects.

There is **no ledger seed** — scheduler is stateless.

## The account spine

Every RasaOS business-ops module (`leads`, `schedule`, `contracts`,
`invoices`, `field-log`, `scheduler`) joins on a stable **account handle**:
`account: @acct-<slug>`. Scheduler owns no record, so the handle attaches to
the entities it schedules *for* — you invoke the engine **for**
`@acct-acme` — and flows onto every produced slot, joining the generated
schedule back to the account. The module never invents or mutates the
account behind the handle; that's the SA-032 account-hub's job when it lands.

## Skills deferred to the build phase

The engine *implementation* and its three skills — `/generate-schedule`,
`/reschedule`, `/check-conflicts` — are **not** in v0.1.0. They are the
build phase, gated per the RasaOS **extract-after-proof** precedent until a
real consumer declares this module in `requires.elements[]` (candidate first
consumers: field-consulting scheduling, `rasa.orchestrator.soccer.club`
scheduling). Scheduler is the one genuine portable-engine candidate of the
six business-ops modules, but it has zero declared pull today — so v0.1.0 is
a shell + spec only. See `content/BUILD_PLAN.md` for the milestones and the
gate.

## See also

- `~/rAI/rasa-os/elements/module-notes/` — the shell precedent (v0.1.0
  shipped exactly this way: spine + spec + seam, skills deferred).
- `content/scheduler-rules.md` — the installed spine.
- `content/BUILD_PLAN.md` — the engine spec + build plan.
- Canon Spec §6 — the `module` kind definition; ELEMENT_CONTRACT.md §7 —
  install policies.
- `~/rAI/rasa-os/elements/REGISTRY.md` — register this Element here on first
  ship.
