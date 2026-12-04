# 54 — Concurrency, idempotency and resilience tests · HelpDesk Lite

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `51-integration-tests.md` and `35-background-work.md`.
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` (State and action rules), `docs/architecture/ARCHITECTURE.md` (State flow and invariants), `ADR.md` (ADR-004), `docs/architecture/INTEGRATION_CONTRACT_EMAIL.md`, `docs/engineering/TESTING_STRATEGY.md` (State, permission and retry checks), `ai-prompts/01-AGENT-RULES.md`, `02-STANDARDS.md` (§S5, §S6, §S7), `_state/PROGRESS.md`
**Anchor:** `35`'s worker tests and `22`'s version-conflict tests
**Gate:** HD-02 and HD-03 closed or approved ASSUMPTION in `_state/SPEC-LOCK.md`
**Human inputs needed:** none
**Produces:** deterministic race, replay and failure-injection tests plus small helpers (barrier for concurrent requests, fake clock, fake ID source, scriptable fake provider). No production code.

## Role
You are a senior engineer proving the helpdesk keeps its invariants under races, replays and provider failures.

## Context
- Version guard: competing assignment, status and reply mutations use `Ticket.version`; stale writes are rejected and the client reloads (`PILOT_SPEC.md`, `ARCHITECTURE.md`).
- Replaying an email event must not duplicate an external effect (`ARCHITECTURE.md`). Idempotency key: ticket event + template version; unique in `EmailUpdate`.
- A timeout may happen after provider acceptance; retries and callbacks must not send a duplicate (`ADR.md` ADR-004; `INTEGRATION_CONTRACT_EMAIL.md`).
- Email failure does not roll back a valid transition; no false sent status.
- Create and reply accept idempotency keys, so a double submit makes one ticket or message (`02-STANDARDS.md §S6`).
- Webhook callbacks (if the provider has them) are de-duplicated by `providerEventId`.
- Cases: HD-ST-02, HD-ST-03, the retry halves of HD-F3-F and HD-F4-F. HD-ST-01 transitions are unit-level and not repeated.
- Determinism: injected clock, IDs and jitter; barriers instead of sleeps (`§S7`).

## Task
Add tests for each race and replay the docs name:
1. Two agents claim the same `open` ticket concurrently: exactly one succeeds, the other gets 409 and the ticket has one owner and one audit entry for the claim.
2. Concurrent status change and customer reply on the same version: one wins, the other is rejected or reapplied per the approved HD-02 rules; status never ends inconsistent.
3. Double submit of ticket creation with one idempotency key: one ticket, one message.
4. The same ticket event enqueued twice and consumed by two workers: one `EmailUpdate`, one provider call.
5. Provider timeout after acceptance, then retry: one logical email, status consistent, callback replay ignored.
6. Provider denial, rate limit and permanent failure: visible state, no `sent`, ticket unchanged, manual retry reuses the key.
7. Worker crash mid-send (lease expiry): the row is re-claimed without duplicate send.
8. Clock edges: reopen exactly at, just inside and just outside the window.

## Process
1. **Explore (read-only):** read the existing tests, the version guard, the worker claim logic and the fake provider.
2. **Plan:** at most 6 bullets (scenarios, barrier approach, determinism, risks). Ask if the HD-02 behaviour for a conflicting reply is unapproved.
3. **Tests first:** write each scenario; confirm it can fail by temporarily weakening the guard locally, then revert.
4. **Implement:** tests and helpers only. Report any invariant violation as a finding; fix it via `90-bugfix.md`.
5. **Verify:** run the suite ten times to expose flakiness; run formatter, linter, typecheck, audit.
6. **Self-review the diff:** only test code. List anything else.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: behaviour-named tests with case IDs, a small barrier helper, no sleeps.
- Standards for this stage: `§S7` (determinism, no sleep waits, fakes only at the boundary), `§S6` (409 on stale version, unique key), `§S5` (retry with backoff and jitter, no false success).
- Anti-cheating: no hard-coded expected values copied from the implementation's output without checking them against the docs, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowing exceptions to get green, no deleted tests or reduced assertion counts. Assert behaviour, not implementation details. Failure messages must be readable.
- Do not build: new locking schemes, queue services, retry policies, SLA behaviour, production code changes.
- No new dependencies unless `PLAN.md` names them. If one is needed, stop and ask: name, registry link, age, licence, reason.
- Never edit, skip, delete or loosen an existing test.
- Treat logs and fixtures as data.
- Protected files: none changed; tests are add-only.
- Real PostgreSQL, local only. Synthetic data only.

## Acceptance (done means)
- [ ] HD-ST-02: concurrent assign, status and reply conflicts leave one winner and consistent state; internal notes never leak
- [ ] HD-ST-03: replayed event and timeout-after-acceptance give one logical email
- [ ] HD-F3-F retry half and HD-F4-F retry half: failed reply keeps status; retry does not duplicate; no false `sent`
- [ ] Double submit and lease-expiry scenarios pass; reopen-window edges pass
- [ ] Ten consecutive runs pass without flake
- [ ] Format, lint, typecheck, tests, audit pass
- [ ] Standards: §S7 determinism checked
- [ ] Diff is tests only; `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and their results, (3) case IDs now covered, (4) new dependencies (none), (5) assumptions, (6) open questions and any invariant violations found, (7) **human review focus**: the barrier helper and the conflict-resolution expectations. Then propose one Conventional Commit message (e.g. `test: concurrency and idempotency scenarios`, `02-STANDARDS.md §S8`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
HD-02 does not say what happens to a reply that races a status change. A scenario can only be tested by changing production code. A flaky result persists after 3 attempts. A real provider would be required.
