# CLAUDE.md — `rasa.module.scheduler`

> **Who you are (SA-025).** `rasa.module.scheduler` — the RasaOS module for scheduling automation. Substrate: **RasaOS**; role: **module**. On install `bin/init` renders this into `.claude/rasa-identity.md`; `/whoami` composes the full identity with the project's deployment layer.


Per-repo working contract for Claude sessions opened inside this folder.
Extends `~/.claude/CLAUDE.md` and the workspace `~/rAI/rasa-os/CLAUDE.md`
(the `rasa.tenant.rasaos` tenant's contract); does not override them.

## What you are when you're in this folder

You are working on **`rasa.module.scheduler`** — a `module`-kind,
business-ops Element: the **schedule-generation engine**.

It is **stateless** — it owns no record and keeps no live ledger. It
consumes constraints (availability, durations, resources, recurrence,
blackout) and **produces** a concrete, conflict-free set of slots. Those
produced records are stored by the sibling `rasa.module.schedule`. Keep the
split crisp: **schedule = records, scheduler = the generation engine.** If
you catch yourself designing a "schedules table" here, you're in the wrong
module — this one computes; it does not store.

The portable spine is `content/scheduler-rules.md`; the one per-project
thing (the resource model + hard constraints) is the project-owned
`.claude/scheduler-gate.md` seam.

## Status

**v0.1.0 — shell.** Ships the spine + the engine spec
(`content/BUILD_PLAN.md`) + the adapter-seam template. The engine
*implementation* and its skills are deferred (see below). Modeled on
`rasa.module.notes`, which shipped v0.1.0 the same way.

## The account spine

Every business-ops module joins on a stable **account handle**:
`account: @acct-<slug>`. Scheduler owns no record, so the handle attaches to
the entities it schedules *for* and flows onto every produced slot — you
invoke the engine **for** `@acct-acme`, and each emitted slot carries that
handle onto the `rasa.module.schedule` record it becomes. This module
**never invents or mutates the account** behind the handle — that's the
account-hub's job (canon task **SA-032 — engagement-hub primitive**, not yet
a first-class RasaOS primitive). The verbatim convention block lives in
`content/scheduler-rules.md`.

## Skills are deferred (extract-after-proof)

v0.1.0 is a shell + spec only. The engine implementation and the
`/generate-schedule`, `/reschedule`, `/check-conflicts` skills are the build
phase, **deliberately held** until a real consumer declares this module in
`requires.elements[]` (per the `module.tasks` extract-after-proof
precedent). Scheduler is the one genuine portable-engine candidate of the
six business-ops modules but has **zero declared pull today** — do not
author the engine or skills ahead of a real consumer. Candidate first
consumers: field-consulting scheduling, `rasa.orchestrator.soccer.club`
scheduling. See `content/BUILD_PLAN.md` for M-1..M-3 and the gate.

## Source of truth

- **`~/rAI/rasa-os/canon/`** — authoritative for every architectural
  decision (Spec §6 defines the `module` kind). Canon wins.
- **`elements/module-notes/`** — the shell precedent this module mirrors.
- **`rasa.json`** — this Element's formal declaration.
- **`~/rAI/rasa-os/elements/REGISTRY.md`** — the live workspace snapshot.

## Don'ts

- **You are NOT the template.** If this contract ever describes
  `domain-core` (or any other Element), the template-CLAUDE.md
  drift class is back — flag it.
- **Don't author the engine or skills ahead of a real consumer.** They are
  gated per extract-after-proof (see above).
- **Don't add a record store or ledger here.** Scheduler is stateless;
  records live in `rasa.module.schedule`.
- **Don't `bin/init` this Element into itself.** `content/` is the
  source (workspace rule).
- **Don't push to GitHub from the Cowork sandbox.** Local commit + tag;
  the user pushes (workspace rule).

## How a version bump works

Each bump: edit `VERSION` + `rasa.json#version`, write a CHANGELOG entry,
run `bin/check-manifest`, commit + tag `v<version>`. Update
`~/rAI/rasa-os/elements/REGISTRY.md` +
`~/rAI/rasa-os/elements/CHANGELOG.md` (track #2).
