# 00 — Playbook · HelpDesk Lite (repo `team-helpdesk`)

For the human who drives the build agents. Prompt-suite files live in `ai-prompts/`. `_state/` always means `ai-prompts/_state/`. Every prompt is plain markdown and works in any coding agent that has file access and a shell.

## 1. Product, stack, gates

- **Product:** HelpDesk Lite, a branded support portal for one SaaS startup (target persona, not a verified customer). Customers read searchable help articles and open tickets. Agents own tickets, change status, reply publicly or add internal notes. Customers get email updates, with one optional WhatsApp deep link (a validated https URL, never a bot or API call). Budget ₹31,000 (provisional, tax unconfirmed).
- **Stack:** one Next.js full-stack app, PostgreSQL (articles, tickets, messages, email jobs), a PostgreSQL-backed email worker (`npm run worker`), one email provider (not yet chosen, HD-03), private attachment storage (dir or bucket, open). Prisma, Node.js and npm are *proposed* in `docs/operations/DEPLOYMENT.md`. TypeScript is a working assumption that `10` must confirm.
- **Gates (from `docs/product/SCOPE.md`):** **M1** scope feasibility (F1 inputs, sample data, access/permissions, provider sandbox success). **M2** reviewable pilot (F1–F4 and failure handling demonstrated on staging). **M3** handover (acceptance tests, repository/export, deployment instructions, restore evidence, named signatory acceptance, a human decision).

## 2. Run order

Order is numeric with **one exception: `16` runs before any `20+` prompt** (it is numerically earlier, so this only matters if you run prompts by group). Two ports-first dependencies are deliberate: `21` and `23` build against an attachment-store port and an email-sender port with in-memory fakes; `33`, `30` and `35` then supply the real adapters and finish the remaining acceptance cases.

| # | Prompt | Mode · fresh chat | Attach | Artifact | Human checkpoint |
|---|---|---|---|---|---|
| 10 | `10-discovery-spec-lock.md` | Read-only · yes | all docs, 01, 02 | `_state/SPEC-LOCK.md` | Owner answers the questions; approve each ASSUMPTION |
| 11 | `11-plan.md` | Plan · yes | docs, 01, 02, SPEC-LOCK | `_state/PLAN.md` | **Approve PLAN.md before running 12** |
| 12 | `12-scaffold.md` | Agent · yes | 01, 02, PLAN | app skeleton, tooling, first commit | Review config files and pinned versions |
| 13 | `13-ci-guardrails.md` | Agent · yes | 01, 02 §S2/§S8 | CI, CODEOWNERS, PR template | Confirm branch protection is set (human) |
| 14 | `14-data-model.md` | Agent · yes | ARCHITECTURE, ADR-002 | schema, migrations, seeds | Review constraints and migration reversibility |
| 15 | `15-auth-permissions.md` | Agent · yes | ADR-003, PILOT_SPEC roles | auth, sessions, role/business checks | Review denial-path tests |
| 16 | `16-cross-cutting-foundations.md` | Agent · yes | 01, 02 §S5/§S6 | logger, env schema, errors, helpers | Review redaction list |
| 20 | `20-feature-F1.md` | Plan→Agent · yes | PILOT_SPEC F1 | articles + search (**golden example**) | Review closely; later prompts imitate it |
| 21 | `21-feature-F2.md` | Plan→Agent · yes | F2, anchor F1 | ticket creation | Review idempotency and redaction |
| 22 | `22-feature-F3.md` | Plan→Agent · yes | F3, anchor F1 | inbox, state machine, replies | Review transition table against HD-02 |
| 23 | `23-feature-F4.md` | Plan→Agent · yes | F4, email contract | email update domain + deep link | Review deep-link allowlist |
| 30 | `30-integration-email.md` | Plan→Agent · yes | email contract | provider client, webhook | Provider sandbox access (human) |
| 33 | `33-files-and-storage.md` | Plan→Agent · yes | F2, HD-05 | private attachment adapter | Review type/size limits |
| 35 | `35-background-work.md` | Plan→Agent · yes | ADR-004 | worker, retry/backoff | Review retry bounds |
| 38 | `38-ui-states-and-a11y.md` | Agent · yes | PRD NFR, 02 §S4 | state components, form fixes | Keyboard walk-through |
| 39 | `39-privacy-consent-retention.md` | Plan→Agent · yes | HD-05, 02 §S3 | consent record, erasure/retention scripts | Counsel reviews notice text (human) |
| 50 | `50-unit-test-gap-pass.md` | Agent · yes | 02 §S7 | extra unit tests | Read every new test |
| 51 | `51-integration-tests.md` | Agent · yes | TESTING_STRATEGY | real-DB tests | Read every new test |
| 52 | `52-e2e-acceptance.md` | Agent · yes | TESTING_STRATEGY | critical-journey e2e | Confirm journeys are minimal |
| 53 | `53-negative-security-privacy-tests.md` | Agent · **fresh, docs only** | docs, 02 §S1 | negative tests | Human reviews every test |
| 54 | `54-concurrency-idempotency-resilience.md` | Agent · yes | PILOT_SPEC state rules | race/replay tests | Review determinism |
| 55 | `55-test-evidence-register.md` | Agent · yes | TESTING_STRATEGY | `docs/engineering/TEST_EVIDENCE.md` | Reviewer name per row |
| 56 | `56-accessibility-and-responsive-checks.md` | Agent · yes | 02 §S4 | axe results, keyboard record | Do the keyboard pass yourself |
| 57 | `57-performance-smoke.md` | Agent · yes | 02 §S12 | query plans, smoke numbers | Review numbers |
| 60 | `60-self-review-and-human-pass.md` | Agent · no (same branch) | diff | cleanup commit | Read whole diff |
| 61 | `61-security-review.md` | Read-only · yes | ARCHITECTURE security model | findings | Triage findings |
| 62 | `62-independent-review.md` | Read-only · **fresh** | docs only | ranked findings | Triage findings |
| 63 | `63-supply-chain-and-license-audit.md` | Agent · yes | lockfile | audit report | Licence decision for client |
| 70 | `70-deployment-staging.md` | Agent · yes | DEPLOYMENT | staging deploy, smoke record | Hosting access (human) |
| 71 | `71-backup-restore-runbook.md` | Agent · yes | DEPLOYMENT | runbook, restore drill record | Witness drill |
| 72 | `72-handover-docs.md` | Agent · yes | final code | `docs/handover/` as-built files, `CHANGELOG.md` | Review facts |
| 73 | `73-release-gate-audit.md` | Read-only · yes | all evidence | pass/fail per gate | Signatory decides; never the agent |
| 90–93 | utilities | as stated in each file | — | — | — |

Use `90-bugfix.md`, `91-change-request.md`, `92-resume-context.md` and `93-dependency-update.md` on demand.

## 3. Traceability: acceptance case → prompt → level

Cases `HD-F1-P` to `HD-F4-F` come from `docs/engineering/TESTING_STRATEGY.md`. `HD-ST-*`, `HD-SEC-*` and `HD-REL-01` are **suite-assigned IDs** for the unnumbered bullets of that file's "State, permission and retry checks", "Security and operational checks" and "Release gate" sections.

| Case | Meaning (short) | Owning prompt(s) | Level |
|---|---|---|---|
| HD-F1-P | authorized author publishes; permitted users find it safely | 20 · 52 | unit + integration · e2e |
| HD-F1-F | unsafe/invalid rejected; drafts/private not public; search failure retryable; no unauthorised publish | 20 · 53 | unit + integration |
| HD-F2-P | verified customer creates ticket and sees reference | 21 · 33 · 52 | integration · e2e |
| HD-F2-F | invalid attachment/over-limit/failed save leaves no partial ticket; access denied; secrets redacted | 21 · 33 · 53 | unit + integration |
| HD-F3-P | agent assigned, transitions, public reply/internal note; customer sees public thread only | 22 · 52 | integration · e2e |
| HD-F3-F | invalid transition/stale version rejected; customer/agent permission limits; failed reply keeps status | 22 · 53 · 54 | unit + integration |
| HD-F4-P | approved event sends one email with status and safe deep link | 23 · 30 · 35 · 52 | integration · e2e (fake provider) |
| HD-F4-F | failure leaves visible retry, no false sent, no duplicate, worker limits, no WhatsApp API call | 23 · 30 · 35 · 54 | unit + integration |
| HD-ST-01 | every legal/illegal transition incl. unassign, customer reply, resolve, reopen, terminal close | 22 · 50 | unit |
| HD-ST-02 | version conflicts on concurrent assign/status/reply; internal notes never leak | 22 · 54 | integration |
| HD-ST-03 | replayed event or timeout-after-acceptance yields one logical email | 23 · 35 · 54 | integration |
| HD-ST-04 | deep link https, allowlisted, no ticket ID/token/sensitive text; disabled renders none | 23 | unit |
| HD-SEC-01 | cross-customer, cross-business and admin-only denials on the server | 15 · 53 | integration |
| HD-SEC-02 | attachments private, type/size checked; logs/exports free of secrets | 33 · 16 · 53 | integration |
| HD-SEC-03 | staging smoke, restore drill, one article/ticket/reply/email verification; sandbox vs live labelled | 70 · 71 · 55 | manual/staging record |
| HD-REL-01 | no unresolved critical/high security, cross-customer or data-loss defect; owner approvals | 61 · 62 · 73 | review + audit |

## 4. Open-decision register

`10` runs first. The owner must answer before the gated prompts run. Source: `docs/product/PILOT_SPEC.md` §3.

| ID | Decision | Owner | Blocks prompts |
|---|---|---|---|
| HD-01 | roles, article visibility, ticket ownership | Client support lead | 14, 15, 20, 21, 22, 38 (M1) |
| HD-02 | transitions, reopen window, assignment, internal-note semantics | Client support lead | 14, 22, 38, 54 |
| HD-03 | email provider, sender, templates, retry/status | Client support lead + provider | 23, 30, 35, 54, 70 |
| HD-04 | WhatsApp deep-link target, text, enablement | Client support lead | 23 |
| HD-05 | attachment types/size, secret redaction, retention | Client support lead | 14, 16, 21, 33, 39, 71 |
| HD-06 | article search fields/ranking, visibility | Client support lead | 20 |
| HD-07 | WhatsApp bot re-scoped to deep link (resolved for the pilot; sign-off required) | Studio lead + Client owner | 23, 91 |
| HD-08 | named acceptance signatory and fixtures | Client owner | 52, 55, 71, 73 (M2/M3) |
| HD-09 | tax, revisions, warranty/support, IP (commercial gate) | Studio lead + Client owner | 63, 72, 73, 91 (no code) |

## 5. Human-only tasks

Client owner/support lead: answer HD-01 to HD-06 and HD-08; approve ASSUMPTIONS in `_state/SPEC-LOCK.md`; supply email provider, sender identity and templates; pick a host, PostgreSQL and attachment storage; create all provider and hosting accounts and credentials; decide on production go-live and DNS; name the acceptance signatory. Studio lead: HD-07 sign-off, HD-09 commercial terms, branch protection and reviewer assignment, counsel engagement, payment release (the agent never marks money received or work accepted).

## 6. Operating the agent safely

- Use a sandbox or dev container. No auto-accept for destructive commands.
- No production credentials and no real customer tickets or personal data in any session. Synthetic data only.
- Keep `.env*` out of agent context (`.cursorignore` or your tool's equivalent, created in `12`).
- Read every file in each diff before committing. Record the AI tool and model in the PR description, not in code.

## 7. Working rules

One stage per chat for long stages. Commit after each green stage. Use Plan mode for `10`, `11`, `91` and the review prompts. Run `53` and `62` in fresh chats. If the agent drifts, revert and refine the prompt instead of patching with follow-ups.

## 8. Skipped prompts

- `32-payments.md` — Skipped: `PAYMENTS` is NO. The app takes no payments (`SCOPE.md`; payments are studio-to-client and separate).
- `34-llm-features.md` — Skipped: `LLM` is NO. No model is called in any doc.
- `36-realtime-or-live-updates.md` — Skipped: `REALTIME` is NO. The docs define a stale-version reload, not live push.

## 9. Known doc gaps and standards conflicts

See §Known gaps in `_state/PROGRESS.md` ("Decisions and deviations" starts from these). Summary:

1. `reopened_or_closed` is one label for what may be two states; reopen target is "assigned/reopened_or_closed per policy" (HD-02).
2. The data model lists no user, role, session, customer or ticket-event entity, and only one `attachmentKey` per message. The email idempotency key ("ticket event + template version") needs a defined event identifier. `14` records assumptions in SPEC-LOCK.
3. Customer identity: `PRD.md` says no public signup by default and F2 says "customer identity is verified", but no mechanism is named (HD-01).
4. "One business" versus `businessId` scoping and "cross-business access is denied": build scoping and test it with two synthetic businesses; build no tenant-admin UI.
5. Agent scope reads "assigned tickets" in one place and "permitted queues" in another; how an agent claims an `open` ticket is not stated (HD-01/HD-02).
6. Which ticket events trigger an email, and whether agent action or the system triggers them, is not defined (HD-03).
7. Delivery webhook is "where supported", so webhook handling may be N/A for the chosen provider.
8. `DEPLOYMENT.md` cites "HD-05/HD-08" for retention; HD-08 is the acceptance signatory. Treated as HD-05.
9. `PRD.md` "Main user journey" and "end user" text is generic template wording (operator, model) that does not describe this product.
10. `TICKET_TRANSITION_RULE` is an env name, while the spec fixes the state machine. Build the fixed machine, and make only the reopen window configurable.
11. `HANDOVER.md` says evidence lives in `TESTING_STRATEGY.md`; `55` writes it to a new `docs/engineering/TEST_EVIDENCE.md` and proposes a link line for a human to add.
12. Baseline vs docs: DPDP notice/consent, erasure and rights hooks, rate limits, request-ID logging, ticket-create idempotency keys and malware scanning are not in the docs. The baseline wins for the first four (minimal technical hooks in `39`, `15`, `16`, `21`). Malware scanning is not built (docs are silent); it is listed as a known limitation.

## 10. For the client's counsel

DPDP applicability, dates and obligations; customer notice and consent wording; erasure and retention periods for tickets, attachments, audit logs and backups; processor terms with the email provider and host (including cross-border processing); breach-intimation procedure; whether support content can carry sensitive data; WhatsApp deep-link wording; licences of dependencies against handover; IP, warranty and tax terms (HD-09). The prompts never state that the product "is compliant".
