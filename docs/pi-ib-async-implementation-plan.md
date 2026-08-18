# `ib-async` Skill Implementation Plan

## Phase 1: Research

- [x] Inspect current JJ state and describe the working change.
- [x] Read root `ibkr-tws-api` collection and skill design docs.
- [x] Read root skill `SKILL.md` and representative safety/reference cards.
- [x] Inspect `ib_async` README, docs, examples, and source-level public API shape.

## Phase 2: Design

- [x] Define loading model: `ibkr-tws-api` first, `ib-async` for wrapper idioms.
- [x] Map `ib_async` objects and methods to canonical TWS API concepts.
- [x] Choose concise reference-card layout.
- [x] Preserve root-skill safety ownership for live order behavior.

## Phase 3: Scaffold

- [x] Create `docs/pi-ib-async-skill-design.md`.
- [x] Create this implementation plan.
- [x] Create `skills/ib-async/SKILL.md` with valid Pi skill frontmatter.
- [x] Create wrapper navigation cards under `skills/ib-async/references/`.
- [x] Create short examples under `skills/ib-async/examples/`.

## Phase 4: Validation

- [ ] Install or register the skill in a Pi skill collection, if desired.
- [ ] Try validation prompts:
  1. "I am debugging ambiguous `ib_async` contract qualification."
  2. "I need to modify an `ib_async` bracket order flow."
  3. "My historical data loop hits pacing errors in `ib_async`."
  4. "Translate this `Trade` fill handling into TWS API callbacks."
- [ ] Refine cards after real agent usage reveals missing navigation details.

## Maintenance Notes

- Keep reference cards short; add links or source search hints instead of copying package docs.
- Re-check `~/Documents/ib_async/` before version-specific updates.
- For order tasks, keep pointing agents to `ibkr-tws-api/references/safety.md` and `orders.md`.
- If exact official semantics are needed, use targeted official IBKR page lookup rather than broad documentation scraping.
