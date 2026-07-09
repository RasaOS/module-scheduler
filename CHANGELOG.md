# CHANGELOG — `rasa.module.scheduler`

Reverse-chronological. Each entry is a version bump.

---

## 0.1.3 — 2026-07-09

### Element identity layer (canon SA-025)

- Added `rasa.identity` ("the RasaOS module for scheduling automation"); `bin/init` generates `.claude/rasa-identity.md` from it every install + stamps project-owned `.claude/rasa-deployment.md`; ships `/whoami`; CLAUDE.md "Who you are" header.

## 0.1.2 — 2026-07-09

### Added generic `/sync` + `/promote` + `/kit`-aware `bin/init` (canon SA-024)

- `bin/init` now clones the Element source into `<project>/kit/<element>/`; `/sync` smart-pulls upstream, `/promote` smart-pushes local edits back upstream (both directory-mirror → installed into consumers).

## 0.1.1 — 2026-07-09

### `parent_kind` → `[domain, tenant]` (canon SA-023)

- The `orchestrator` kind was folded into `tenant`; this module now mounts into a tenant or a domain (`requires.parent_kind: ["domain", "tenant"]`, was `["domain", "orchestrator"]`).

## 0.1.0 — initial shell

The first cut of `rasa.module.scheduler`: a clean, honest **shell** — the
spine + the engine specification + the adapter seam. **No engine
implementation, no skills, no ledger** (scheduler is a stateless engine).
Skills are deferred to a build phase per the RasaOS **extract-after-proof**
precedent (`module.notes` shipped v0.1.0 the same way). The account-handle
spine is threaded through the spine and the spec.

Ships:

- **`content/scheduler-rules.md`** — the portable engine spine (installs to
  `.claude/scheduler-rules.md`, Element-owned): the engine contract
  (inputs → output), the recurrence grammar (one-off / daily / weekly /
  interval / RRULE-lite — an explicit RFC-5545 subset), the conflict/overlap
  rules (half-open resource overlap, blackout, optional min-gap + capacity),
  the resource-assignment rules (eligibility → least-loaded → optional
  stickiness → never double-book), and the **schedule-vs-scheduler split**
  (records vs engine). Carries the verbatim account-handle convention block.
- **`content/README.md`** — what the module ships + where it installs
  (author-time doc).
- **`content/BUILD_PLAN.md`** — the v0.1.0 engine spec + honest build plan:
  the I/O contract, recurrence grammar, conflict + assignment rules, the
  `.claude/scheduler-gate.md` seam, and the **deferred** engine
  implementation + `/generate-schedule` + `/reschedule` + `/check-conflicts`
  skills (M-1..M-3), gated on a real consumer.
- **`seed/scheduler-gate.md.template`** — the adapter seam (installs to
  `.claude/scheduler-gate.md`, project-owned, skip-if-exists): the project's
  resource model (people / rooms / fields / equipment) + hard constraints
  (blackout, business hours, min-gaps, caps). Placeholder-free; honest
  defaults + per-vertical examples. Generation hard-stops until the resource
  model is filled.
- **`seed/rasa.lock.json.template`** — Connection-Contract lockfile,
  SHA-stamped at init (unchanged from the fork).

Honest scope: scheduler is the **one genuine portable-engine candidate** of
the six business-ops modules, but it has **zero declared pull today**. v0.1.0
is a shell + engine spec only; the engine implementation — and whether it
eventually graduates to a `domain` or stays a `module` — is gated on a real
consumer (candidates: field-consulting scheduling,
`rasa.orchestrator.soccer.club` scheduling).

Housekeeping: stripped the domain-core fork scaffold (SHAPE.md, agents/,
rules/, skills/, output-style-enforcement/, seed CLAUDE.md + output-style
templates). `bin/check-manifest` GREEN.
