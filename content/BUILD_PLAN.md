# `rasa.module.scheduler` — Specification & Build Plan

**Status:** v0.1.0 = spine + engine spec + seam template. There is no owned
record and no ledger (this module is a stateless engine). The engine
*implementation* and its three skills are the build phase (M-1..M-3 below),
deliberately gated.

This is the author-time specification. The installed spine is
`content/scheduler-rules.md`; this file is the design record behind it.

---

## HONEST SCOPE / deferred (read this first)

Scheduler is the **one genuine portable-engine candidate** among the six
business-ops modules — the recurrence/conflict/assignment math really is
vertical-agnostic. But it has **zero declared pull today**: no domain or
orchestrator lists `rasa.module.scheduler` in `requires.elements[]`. So:

- **v0.1.0 is a SHELL + engine SPEC only.** The spine + this spec + the
  seam template. **No engine implementation, no skills.**
- **The engine implementation is the build phase**, gated per the RasaOS
  **extract-after-proof** precedent (the same discipline that held
  `module.tasks`' skills and `module.billing` entirely). Building the
  expand → conflict-check → assign algorithm before a real consumer would
  repeat the premature-abstraction trap the substrate explicitly avoids.
- **Graduation is undecided.** Whether scheduler eventually becomes a
  `domain` (if the engine grows rich enough to warrant its own vertical) or
  stays a `module` is a call the **first real consumer** makes, not a guess
  made now. Candidate first consumers:
  - **field-consulting scheduling** — generating visit schedules for
    consultants across accounts.
  - **`rasa.orchestrator.soccer.club` scheduling** — the club's training /
    match / field-booking generation (it already models schedules,
    complexes, and fields as concerns).

The decisive test is the same as every other module: does the engine
contract survive a second consumer without warping? If yes, the horizontal
thesis holds. If the seam or the recurrence grammar needs reshaping, we were
spec'ing an instance — better to find that out against a real consumer than
to bake a guess into an implementation.

---

## Why this module exists (and why it's engine-shaped)

The six business-ops modules split cleanly into **records** and one
**engine**:

- `leads`, `schedule`, `contracts`, `invoices`, `field-log` each own a
  **record** with a lifecycle and a live ledger.
- `scheduler` owns **no record**. It is the computation that *produces* the
  `schedule` records: given availability + durations + resources +
  recurrence + blackout, emit a concrete, conflict-free set of slots.

The schedule-vs-scheduler split is the crux and must stay crisp:

> **schedule = records (a live ledger), scheduler = the generation engine
> (stateless).**

Conflating them is the failure mode. A schedule you *write down* is
`module.schedule`. The act of *computing which appointments should exist* is
`module.scheduler`. The engine hands its output to the record module; it
never stores anything itself.

## Non-goals (hard boundaries)

- **Not a record store.** Scheduler keeps no ledger and owns no file the
  project grows. The produced slots live in `rasa.module.schedule`. If you
  find yourself designing a "schedules table" here, you're in the wrong
  module.
- **Not a calendar UI / notifier.** Rendering, reminders, and invites are
  downstream of the produced set, not the engine's job.
- **Not full RFC 5545.** The recurrence grammar is an explicit subset
  (RRULE-lite). Monthly-by-position, `BYSETPOS`, timezone gymnastics, and
  rich `EXDATE` are out of scope and are rejected honestly, not
  mis-expanded.
- **Not the account hub.** Like every sibling, scheduler references accounts
  by the `@acct-<slug>` handle and never invents/mutates the account record
  (SA-032 — engagement-hub primitive).

---

## The engine contract (the entity model, for an engine)

Scheduler has no owned *record*, so its "entity model" is its **I/O
contract** — the shape of what it consumes and produces.

### INPUTS

| Input | Shape | Source |
|---|---|---|
| **account** | `@acct-<slug>` handle — who/what the schedule is for | caller (the invocation is *for* an account) |
| **availability windows** | time ranges slots may fall in (global + per-resource) | caller + seam |
| **durations** | slot length (fixed, or per slot-type) | caller |
| **resources** | people / rooms / fields / equipment, with eligibility, capacity, availability | **seam** (`.claude/scheduler-gate.md`) |
| **recurrence rules** | the pattern expanding intent → many slots | caller (recurrence grammar) |
| **blackout / conflict constraints** | dates no slot may occupy + overlap/min-gap/capacity rules | seam + spine defaults |

### OUTPUT

A **concrete set of slots/assignments** — each an explicit
`{start, end, resource(s), account: @acct-<slug>}` tuple, conflict-free per
the rules, **proposed for human ratification**, ready to be handed to
`rasa.module.schedule` to store. Deterministic: same inputs → same output;
ties broken by a stated stable rule. The engine returns; it does not
persist and it does not auto-write.

### Recurrence grammar (the supported subset)

`one-off` · `daily` (every N days in a range) · `weekly` (given weekdays in
a range) · `interval` (every N days/weeks) · `RRULE-lite` (`FREQ` DAILY|
WEEKLY, `INTERVAL`, `BYDAY`, one of `COUNT`|`UNTIL`). Anything outside the
subset is rejected. Full grammar + the exact ceiling live in
`scheduler-rules.md`.

### Conflict + assignment rules (summary)

- **Conflict:** resource overlap (half-open `[start, end)`), blackout
  collision, optional seam-defined min-gap and capacity.
- **Resolution order:** drop blackout collisions → resolve resource/min-gap/
  capacity by stable priority (default earlier-requested; ties by account
  handle). Every dropped/shifted candidate is reported with a reason.
- **Assignment:** eligibility → least-loaded → optional stickiness → never
  double-book. Assignment is part of generation, not a separate pass.

Full rules in `scheduler-rules.md`.

---

## The adapter seam — `.claude/scheduler-gate.md`

The engine is portable because the *math* is fixed but the *resources and
constraints* are not. The seam holds the two things that genuinely vary per
vertical:

1. **Resource model** — the inventory the engine assigns from (people,
   rooms, fields, equipment) with eligibility, capacity, and availability
   windows.
2. **Hard constraints** — blackout dates, min-gaps, business hours, per-
   resource caps.

Generation **hard-stops if the resource model is unset** — an engine with no
resources to assign has nothing to compute. This mirrors `module.tasks`'
done-gate and `module.releases`' release-gate: the horizontal core is the
computation; the vertical part is *what you're computing over*. Ships
placeholder-free (honest defaults + commented examples) per the documented
skip-if-exists policy gap.

---

## The account spine

Every business-ops module joins on a stable **account handle**:
`account: @acct-<slug>`. Scheduler owns no record, so the handle attaches to
the entities it schedules *for* and flows through onto every produced slot:
you invoke the engine **for** `@acct-acme`, and each emitted slot carries
`@acct-acme` onto the `rasa.module.schedule` record it becomes. The engine
stamps the handle; it never resolves, invents, or mutates the account behind
it (that's the SA-032 account-hub's job when it lands). The verbatim
convention block is in `scheduler-rules.md → Customer / Account reference`.

---

## Skills (the build phase — M-1..M-3)

Three skills, thin drivers over the engine. The engine algorithm itself is
the substantive build work; the skills expose it. Held until a real consumer
declares the module.

### M-1 — `/generate-schedule`
- **`/generate-schedule`** — the core path: constraints → concrete slots.
  Reads `.claude/scheduler-gate.md` for the resource model (**hard-stops if
  unset**), takes the account + availability + durations + recurrence intent,
  expands recurrence, filters blackout, resolves conflicts, assigns
  resources, and surfaces the proposed conflict-free set (with any rejections
  + reasons) for the human to ratify. Never auto-writes; the ratified set is
  handed to `rasa.module.schedule`.

### M-2 — `/reschedule`
- **`/reschedule`** — regenerate a subset when inputs change (a resource goes
  unavailable, a blackout is added, a duration changes). Recomputes only the
  affected slots, preserves untouched ones, and reports the delta. Same
  hard-stop + ratify discipline.

### M-3 — `/check-conflicts`
- **`/check-conflicts`** — read-only. Given an existing set (e.g. from
  `module.schedule`) plus the seam's constraints, report every conflict
  (resource overlap, blackout collision, min-gap/capacity violation) without
  changing anything. The diagnostic path.

**Style/quality bar:** match the sibling modules' SKILL.md files — a crisp
operation list, honest hard-stop behavior, no invented plumbing. Fan-out
plan: author `/generate-schedule` (which forces the engine implementation)
as the reference, then `/reschedule` and `/check-conflicts` against it.

---

## The gate — when to build the engine + skills

Per the extract-after-proof precedent, hold the engine implementation until
**one real consumer** declares `rasa.module.scheduler` in its
`requires.elements[]` — the field-consulting or `orchestrator.soccer.club`
scheduling case above. Building the engine before that would spec an
instance as if it were the abstraction. When the consumer lands, its real
resource model + recurrence needs are the test the spec must survive.

---

## Version plan

- **v0.1.0 (this)** — spine (`scheduler-rules.md`) + engine spec (this file)
  + seam template. No engine, no skills, no ledger (it's stateless). Local
  shell.
- **v0.2.0** — engine implementation + M-1..M-3 skills, once a second
  consumer declares the module. `bin/init` smoke-tested into that consumer.
- **v1.0.0** — the engine contract + recurrence grammar + seam format locked
  after the engine has run for at least one real vertical (and the
  domain-vs-module graduation question is answered).
