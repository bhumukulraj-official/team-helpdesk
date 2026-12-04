# Progress ledger · HelpDesk Lite

Build agents update this file at the end of every stage. Status values for prompts: `NOT STARTED`, `IN PROGRESS`, `DONE`, `BLOCKED`. For cases: `NOT RUN`, `PASS`, `FAIL`. Never mark `PASS` without a recorded run in `docs/engineering/TEST_EVIDENCE.md`.

## Prompts

| Prompt | Stage | Status |
|---|---|---|
| 10-discovery-spec-lock | Start | NOT STARTED |
| 11-plan | Start | NOT STARTED |
| 12-scaffold | Start | NOT STARTED |
| 13-ci-guardrails | Start | NOT STARTED |
| 14-data-model | Start | NOT STARTED |
| 15-auth-permissions | Start | NOT STARTED |
| 16-cross-cutting-foundations | Start | NOT STARTED |
| 20-feature-F1 | Build | NOT STARTED |
| 21-feature-F2 | Build | NOT STARTED |
| 22-feature-F3 | Build | NOT STARTED |
| 23-feature-F4 | Build | NOT STARTED |
| 30-integration-email | Build | NOT STARTED |
| 33-files-and-storage | Build | NOT STARTED |
| 35-background-work | Build | NOT STARTED |
| 38-ui-states-and-a11y | Build | NOT STARTED |
| 39-privacy-consent-retention | Build | NOT STARTED |
| 50-unit-test-gap-pass | Test | NOT STARTED |
| 51-integration-tests | Test | NOT STARTED |
| 52-e2e-acceptance | Test | NOT STARTED |
| 53-negative-security-privacy-tests | Test | NOT STARTED |
| 54-concurrency-idempotency-resilience | Test | NOT STARTED |
| 55-test-evidence-register | Test | NOT STARTED |
| 56-accessibility-and-responsive-checks | Test | NOT STARTED |
| 57-performance-smoke | Test | NOT STARTED |
| 60-self-review-and-human-pass | Review | NOT STARTED |
| 61-security-review | Review | NOT STARTED |
| 62-independent-review | Review | NOT STARTED |
| 63-supply-chain-and-license-audit | Review | NOT STARTED |
| 70-deployment-staging | Ship | NOT STARTED |
| 71-backup-restore-runbook | Ship | NOT STARTED |
| 72-handover-docs | Ship | NOT STARTED |
| 73-release-gate-audit | Ship | NOT STARTED |

Utilities `90`–`93` are on-demand and not tracked here. Skipped: `32`, `34`, `36` (see `00-PLAYBOOK.md` §8).

## Acceptance cases

Source: `docs/engineering/TESTING_STRATEGY.md`. IDs marked (S) are suite-assigned for unnumbered checks in that file.

| Case | Owning prompt(s) | Level | Status |
|---|---|---|---|
| HD-F1-P | 20, 52 | unit + integration, e2e | NOT RUN |
| HD-F1-F | 20, 53 | unit + integration | NOT RUN |
| HD-F2-P | 21, 33, 52 | integration, e2e | NOT RUN |
| HD-F2-F | 21, 33, 53 | unit + integration | NOT RUN |
| HD-F3-P | 22, 52 | integration, e2e | NOT RUN |
| HD-F3-F | 22, 53, 54 | unit + integration | NOT RUN |
| HD-F4-P | 23, 30, 35, 52 | integration, e2e (fake provider) | NOT RUN |
| HD-F4-F | 23, 30, 35, 54 | unit + integration | NOT RUN |
| HD-ST-01 (S) | 22, 50 | unit | NOT RUN |
| HD-ST-02 (S) | 22, 54 | integration | NOT RUN |
| HD-ST-03 (S) | 23, 35, 54 | integration | NOT RUN |
| HD-ST-04 (S) | 23 | unit | NOT RUN |
| HD-SEC-01 (S) | 15, 53 | integration | NOT RUN |
| HD-SEC-02 (S) | 33, 16, 53 | integration | NOT RUN |
| HD-SEC-03 (S) | 70, 71, 55 | manual/staging record | NOT RUN |
| HD-REL-01 (S) | 61, 62, 73 | review + audit | NOT RUN |

## Known gaps (from the planning docs; confirm in `10`)

1. `reopened_or_closed` may be one state or two; reopen target unclear (HD-02).
2. No user, role, session, customer, ticket-event or attachment-metadata entity in the documented model; only one `attachmentKey` per message.
3. Customer identity mechanism undefined while public signup is off and anonymous ticket creation is denied (HD-01).
4. "One business" versus `businessId` scoping and cross-business denial tests.
5. Agent scope ("assigned tickets" versus "permitted queues") and how an agent claims an `open` ticket.
6. Which ticket events trigger an email, and who triggers them (HD-03).
7. Delivery webhook only "where supported".
8. `DEPLOYMENT.md` cites HD-08 for retention; treated as HD-05.
9. `PRD.md` journey text is generic template wording.
10. `TICKET_TRANSITION_RULE` env name versus a fixed state machine.
11. Evidence register location differs between `HANDOVER.md` and this suite.
12. Baseline items absent from the docs: DPDP consent/rights hooks, rate limits, idempotency keys on create/reply, malware scan (not built).

## Decisions and deviations

(none yet)
