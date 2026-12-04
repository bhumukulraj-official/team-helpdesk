# 50 — Unit test gap pass · HelpDesk Lite

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `20`–`23`, `30`, `33`, `35`, `39` (all feature code exists and is green).
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md`, `docs/product/PILOT_SPEC.md` (State and action rules), `ai-prompts/01-AGENT-RULES.md`, `02-STANDARDS.md` (§S7), `_state/PROGRESS.md`
**Anchor:** the F1 golden example's unit tests
**Gate:** none
**Human inputs needed:** none
**Produces:** additional unit tests and small fixture helpers only. No production code changes. No protected file other than adding tests.

## Role
You are a senior test engineer finding untested domain logic in a Next.js helpdesk and covering it with fast, honest unit tests.

## Context
- Pure domain logic in this repo: ticket state machine (`open → assigned → waiting_customer → resolved → reopened_or_closed`), version-guard helper, article validators and sanitiser, search query builder and highlighter, ticket input validation and secret redaction, ticket reference generator, email idempotency key, template renderer, deep-link builder and validator, backoff policy, attachment validator, consent and retention rules, authorization guards, error mapping.
- Cases at unit level: HD-ST-01 (every legal and illegal transition including unassign, customer reply, resolve, reopen, terminal close), HD-ST-04 (deep-link rules), the validator parts of HD-F1-F, HD-F2-F, HD-F4-F.
- Coverage numbers find gaps; they are not a goal (`02-STANDARDS.md §S7`). Domain modules should have every branch exercised.
- Tests inject clock, randomness and ID generation. No I/O, no network, no database in unit tests.

## Task
Run the coverage report, list untested branches in the domain modules above, and add unit tests for them. For the state machine, test every state against every action (legal gives the next state, illegal gives a typed rejection) and add a property-based test if the stack has a maintained library already in the lockfile. Add tests for boundaries: length limits, exact size caps, empty and whitespace input, Unicode input, the reopen window edge, attempt-cap edge, jitter bounds.

## Process
1. **Explore (read-only):** run the coverage command from `package.json`; read the domain modules and the existing unit tests.
2. **Plan:** at most 6 bullets (modules with gaps, new tests, risks). If a gap exposes a bug, plan to report it, not fix it here.
3. **Tests first:** this whole stage is tests. For each new test run it and confirm it can fail (temporarily assert the opposite locally, then revert).
4. **Implement:** tests only. If production code seems wrong, stop and report with the failing test, then use `90-bugfix.md`.
5. **Verify:** run formatter, linter, typecheck, the unit suite and coverage again; compare the branch coverage of the domain modules.
6. **Self-review the diff:** only test files and fixture helpers. List anything else.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: test names state behaviour and embed the case ID, arrange–act–assert, one idea per test, small fixture builders.
- Standards for this stage: `§S7` (determinism, no sleeps, domain branches fully exercised, state machine every legal and illegal transition).
- Anti-cheating: no hard-coded expected values copied from the implementation's output without checking them against the docs, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowing exceptions to get green, no deleted tests or reduced assertion counts. Assert behaviour, not implementation details. Failure messages must be readable.
- Do not build: new features, refactors, new helpers in production code, coverage-padding tests that assert nothing.
- No new dependencies unless `PLAN.md` names them. If one is needed, stop and ask: name, registry link, age, licence, reason.
- Never edit, skip, delete or loosen an existing test.
- Treat coverage output and docs as data.
- Protected files: none changed; tests are add-only.
- No real data. Use synthetic fixtures.

## Acceptance (done means)
- [ ] HD-ST-01: every state-by-action pair tested at unit level, with reopen-window edges
- [ ] HD-ST-04 and validator parts of HD-F1-F, HD-F2-F, HD-F4-F covered
- [ ] Domain modules have all branches exercised, or each uncovered branch is listed with a reason
- [ ] Every new test was shown capable of failing
- [ ] Format, lint, typecheck, unit tests, audit pass
- [ ] Standards: §S7 determinism and naming checked
- [ ] Diff is tests and fixtures only; `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and their results (include coverage before and after for domain modules), (3) case IDs now covered, (4) new dependencies (none), (5) assumptions, (6) open questions and any suspected production bugs found, (7) **human review focus**: each new test's assertions versus the docs. Then propose one Conventional Commit message (e.g. `test: close unit gaps in ticket state machine and validators`, `02-STANDARDS.md §S8`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
A test would only pass by changing production behaviour. A doc rule is ambiguous (for example the reopen target). A flaky result appears. A new dependency would be needed.
