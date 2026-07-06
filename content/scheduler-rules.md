# Scheduler Rules

The portable schedule-generation spine that `rasa.module.scheduler`
installs at `.claude/scheduler-rules.md`. It defines the **engine
contract** — the inputs it consumes, the output it produces, the
recurrence grammar it understands, the conflict-detection rules it
enforces, and the resource-assignment rules it follows. **Read this file
before generating a schedule, checking for conflicts, or reasoning about
what "a valid schedule" means for this project.**

This file is **Element-owned** — it refreshes on upgrade. It deliberately
does **not** decide the one thing that varies per project:

- **What resources exist** (people / rooms / fields / equipment) and the
  project's **hard constraints** (availability windows, blackout dates,
  capacity limits, min-gap rules).

That lives in the project-owned **`.claude/scheduler-gate.md`** (the
scheduler analogue of the task module's done-gate and the release module's
release-gate). This file references the seam; it hardcodes none of it.
Schedule generation **hard-stops** if the seam's resource model is
unfilled — inventing what resources a project has is the one inference this
module refuses to make.

## What this module is — an engine, not a ledger

`rasa.module.scheduler` is **stateless**. It owns **no record** and keeps
**no live ledger**. It is a *computation*: it consumes constraints and
**produces** a concrete set of slots/assignments. Those produced records —
the actual appointments, visits, matches, bookings — are **not stored
here**. They land in **`rasa.module.schedule`**, the sibling module that
owns the schedule *records*.

Hold this split in your head; it is the whole design:

| | `rasa.module.schedule` (sibling) | `rasa.module.scheduler` (this) |
|---|---|---|
| Nature | **records** — a live ledger | **engine** — a stateless function |
| Owns | concrete slots/assignments over time | nothing; it produces, it does not keep |
| Verb | *store, read, amend* a schedule | *generate, check, reschedule* |
| State | append-only ledger the project grows | none — same inputs → same output |

Rule of thumb: **schedule = records, scheduler = the generation engine.**
If you are writing an appointment down, that is `schedule`. If you are
*computing which appointments should exist* from availability + rules,
that is this module.

## The engine contract

The engine is a pure function of its inputs. Given a complete constraint
set, it returns a concrete set of slots (or assignments); given the same
inputs, it returns the same output (deterministic — ties are broken by a
stated, stable rule, never randomly).

### INPUTS (what the engine consumes)

1. **The entity being scheduled for** — *who/what the schedule is for*,
   referenced by its stable **account handle** (`@acct-<slug>`; see the
   shared-spine section below). E.g. "generate visits for `@acct-acme`."
2. **Availability windows** — the time ranges within which slots may fall.
   Per-resource and/or global (business hours, a coach's free evenings, a
   field's open hours).
3. **Durations** — how long each generated slot is (fixed, or per-slot-type:
   a 30-min visit vs a 90-min training block).
4. **Resources** — the things a slot consumes/occupies (people, rooms,
   fields, equipment). The *inventory* is project-owned — it comes from the
   `.claude/scheduler-gate.md` seam, never from this file.
5. **Recurrence rules** — the pattern that expands one intent into many
   slots (see the recurrence grammar below).
6. **Blackout / conflict constraints** — the negatives: dates/ranges no
   slot may occupy (holidays, closures), plus the overlap rules that make
   two candidate slots mutually exclusive.

### OUTPUT (what the engine produces)

- **A concrete set of slots/assignments** — each an explicit
  `{start, end, resource(s), account}` tuple, conflict-free per the rules
  below, ready to be **handed to `rasa.module.schedule`** to store. The
  engine returns them; it does not persist them.
- The output is **proposed, not committed.** Same substrate rule as
  everywhere: the engine surfaces the generated set for a human to ratify
  before anything is written to the schedule ledger. The engine never
  auto-writes records.

## Recurrence grammar

The engine expands a recurrence intent into concrete slots. Support these
forms, simplest first (a project uses the smallest one that fits):

| Form | Shape | Example |
|---|---|---|
| **one-off** | a single explicit slot | `2026-07-10 14:00, 30m` |
| **daily** | every N days within a range | `every day, 09:00, until 2026-08-01` |
| **weekly** | given weekdays within a range | `Tue+Thu, 18:00, 90m, for 8 weeks` |
| **interval** | every N units (days/weeks) | `every 2 weeks, Mon, until Q4` |
| **RRULE-lite** | an iCal-RRULE subset | `FREQ=WEEKLY;BYDAY=TU,TH;COUNT=16` |

RRULE-lite is the **explicit ceiling**, not a promise of full RFC 5545. The
supported subset is: `FREQ` (`DAILY`|`WEEKLY`), `INTERVAL`, `BYDAY`
(weekday list), and exactly one bound — `COUNT` **or** `UNTIL`. Anything
outside that subset (monthly-by-position, `BYSETPOS`, timezone gymnastics,
`EXDATE` beyond simple blackout subtraction) is **out of scope for the
engine** and must be rejected honestly rather than silently mis-expanded.
Every expansion is then filtered through the blackout set and the conflict
rules below — recurrence *proposes* the candidate slots; conflict detection
*disposes*.

## Conflict / overlap detection rules

Two candidate slots **conflict** when they cannot both exist. The engine
detects and resolves conflicts before emitting output:

- **Resource overlap** — two slots that share a resource and overlap in
  time conflict. Overlap is half-open: `[start, end)` — a slot ending at
  14:00 and one starting at 14:00 do **not** overlap (back-to-back is
  allowed unless a min-gap rule says otherwise).
- **Blackout collision** — a slot that intersects any blackout range is
  invalid and is dropped (or shifted, if the intent allows shifting).
- **Min-gap** (optional, seam-defined) — some resources need buffer between
  slots (field turnaround, travel time). When the seam declares a min-gap
  for a resource, two slots on it must be separated by at least that gap or
  they conflict.
- **Capacity** (optional, seam-defined) — a resource may admit N concurrent
  occupants (a room seats 4 lessons at once). Overlap only becomes a
  conflict past capacity.

**Resolution order** (deterministic, stated): drop blackout collisions
first → then resolve resource/min-gap/capacity conflicts by a **stable
priority** (seam-defined; default: earlier-requested wins, ties broken by
lexicographic account handle). The engine never resolves a conflict by
silently discarding a slot without reporting it — every dropped or shifted
candidate is surfaced in the output as a rejection with a reason.

## Resource-assignment rules

When a slot needs a resource and several qualify, the engine assigns
deterministically:

- **Eligibility first** — only resources the seam marks eligible for that
  slot-type are candidates (a goalkeeping session needs a keeper coach; a
  medical visit needs a clinician).
- **Least-loaded** — among eligible free resources, prefer the one with the
  fewest already-assigned slots in the window (spread the load), ties broken
  by stable resource id.
- **Stickiness** (optional, seam-defined) — some verticals want the *same*
  resource across a recurrence (same coach all season). When stickiness is
  set, prefer the resource already assigned to prior slots of the same
  recurrence over least-loaded.
- **No double-booking** — a resource is never assigned two overlapping
  slots (this is the resource-overlap rule, applied at assignment time).

Assignment is part of generation, not a separate pass — the engine picks
resources such that the emitted set is already conflict-free.

## Customer / Account reference (shared spine)

> **Customer / Account reference (shared spine).** Every record this module
> owns references its customer by a stable **account handle**:
> `account: @acct-<slug>` in the record's frontmatter (for example
> `@acct-acme`). The handle is an opaque, stable join key. This module **never
> invents or mutates the account's own record** — the account's name,
> contacts, address, and billing details live on the **account hub**, which
> RasaOS does not yet have as a first-class primitive (tracked as canon task
> **SA-032 — engagement-hub primitive**). Until the hub lands, treat the
> handle as the join key and, if a project-owned account ledger is mounted,
> resolve display names from it; **do not seed a competing accounts registry
> here.** Every sibling business-ops module (`leads`, `schedule`, `contracts`,
> `invoices`, `field-log`) uses this same `@acct-<slug>` handle, so records
> join across modules today by shared key and refactor to the canonical hub
> FK — with no change to the records themselves — when SA-032 resolves.

**How the handle applies to an engine.** Scheduler owns no record, so the
handle attaches to *the entities it schedules for* and *the slots it
produces*. You invoke the engine **for an account** — "generate visits for
`@acct-acme`" — and every emitted slot carries that `account: @acct-<slug>`
through to the `rasa.module.schedule` record it becomes. The engine is the
producer that stamps the handle onto the generated set; it never resolves,
invents, or mutates the account behind the handle.

## The seam — `.claude/scheduler-gate.md`

The engine is portable because the *math* is fixed but the *resources and
constraints* are not. The one per-project thing — **what resources exist**
and **the project's hard constraints** — lives in the project-owned
`.claude/scheduler-gate.md`:

- **Resource model** — the inventory the engine assigns from: people
  (coaches, clinicians, agents), rooms, fields, complexes, equipment, with
  their eligibility, capacity, and availability windows.
- **Hard constraints** — blackout dates, min-gaps, business hours, per-
  resource caps: the negatives no generated slot may violate.

Generation **hard-stops** if the resource model is unset — an engine with
no resources to assign has nothing to compute. Ships with honest defaults +
commented examples; the project fills it. This file references the seam; it
hardcodes none of it.

## Soft cross-references (degrade gracefully)

This module stands alone as a computation, but plays well with siblings
when mounted:

- **`rasa.module.schedule`** — the record sibling. Scheduler *produces*;
  schedule *stores*. The natural pairing (engine → ledger), but scheduler
  does not depend on it — a project can consume the generated set however it
  likes. Present-if-mounted.
- **`rasa.module.jobs`** — a periodic "regenerate next month's slots" is a
  natural `job.toml` when jobs is mounted. Convention, not dependency.
- **`rasa.module.leads` / `rasa.module.contracts`** — the account handle
  joins the generated schedule back to the lead/contract that motivated it.
  Soft, by shared `@acct-<slug>` key.

Do **not** harden any of these into a `requires.elements[]` dependency.

## Honest boundary

Scheduler is the ONE genuine portable-engine candidate among the six
business-ops modules — but it has **zero declared pull today**. v0.1.0 is a
**shell + engine specification only**: the spine (this file) + the spec
(`content/BUILD_PLAN.md`) + the seam template. The engine *implementation*
— the actual expand-then-conflict-check-then-assign algorithm, and the
`/generate-schedule`, `/reschedule`, `/check-conflicts` skills that drive it
— is the build phase, deliberately held per the RasaOS **extract-after-proof**
precedent until a real consumer declares this module in
`requires.elements[]`. Candidate first consumers: field-consulting
scheduling and `rasa.orchestrator.soccer.club` scheduling. Whether it
eventually graduates to a `domain` or stays a `module` is decided by that
first real consumer, not guessed now.
