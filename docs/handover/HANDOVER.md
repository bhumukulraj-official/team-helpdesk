# Handover — HelpDesk Lite

**Handover checklist. No delivery, payment, source transfer or client acceptance has occurred.** Budget: ₹31,000 provisional, not proof of paid work.

## Deliverable register

| Item | Current status | Evidence required |
|---|---|---|
| Approved request/quote/agreement | Not supplied | Signed scope, price/tax, revisions, support and schedule |
| Source repository and license/IP terms | Not built / not agreed | Real repository/archive, version/commit, dependency notices |
| F1–F4 workflow | Not implemented | Sanitized demonstration and pass/fail evidence for articles, tickets, agent ownership/replies and email updates |
| Live/staging application and worker | Not deployed | HTTPS URL, customer/agent/admin access and smoke result |
| Database/schema and migrations | Proposed only | Migration files, export and tested isolated restore |
| Private attachment storage | Not configured | Access policy, redaction and customer/agent-scoped download evidence |
| Email provider and credentials | Not configured | Client-owned sender/templates, sandbox/live evidence and rotated secrets |
| Operational transfer | Not performed | Commands, worker/queue, monitoring, backup owner and incident runbook |
| Final client acceptance | Not recorded | Named support lead signatory and approval date |

## Product-specific artifacts to verify

- Searchable help articles with approved public/private visibility and safe content.
- Customer ticket creation with private attachments, secret redaction and customer-only access.
- Agent inbox with ownership separate from role, approved status transitions, public replies and internal notes invisible to customers.
- Email update with provider message ID/status and optional safe WhatsApp deep link; retry evidence shows no duplicate email and no ticket rollback.
- Permission evidence: customer/agent/admin/worker/anonymous cannot exceed approved ticket, article, attachment or configuration access.

## Open integration/compliance gates

- HD-01: customer/agent/admin roles, article visibility and ticket ownership — Client support lead — **Open — blocker**.
- HD-02: ticket transitions, reopen window, assignment and internal-note semantics — Client support lead — **Open — blocker**.
- HD-03: email provider, sender identity, templates and retry/status semantics — Client support lead + provider — **Open — blocker**.
- HD-04: WhatsApp deep-link target, text and enablement — Client support lead — **Open — blocker**.
- HD-05: attachment types/size, secret redaction and support-content retention — Client support lead — **Open — blocker**.
- HD-06: article search fields/ranking and public/private visibility — Client support lead — **Open — blocker**.
- HD-07: WhatsApp bot re-scoped to optional deep link — Studio lead + Client owner — **Resolved for this pilot, client sign-off required**.
- HD-08: named acceptance signatory and representative article/ticket fixtures — Client owner — **Open — blocker**.
- HD-09: tax, revisions, warranty/support and IP terms — Studio lead + Client owner — **Open — commercial gate**.

## Source and access transfer procedure

Transfer the actual source, lockfile, proposed commands, worker configuration, redacted `.env.example`, migrations, article/ticket/template rule versions, synthetic fixtures, email/attachment samples and known limitations. Invite the client to its own hosting, storage and email provider rather than emailing passwords. Rotate temporary email/session secrets and remove developer access only after the client verifies articles, tickets, email and restore. Confirm article/ticket/attachment/email export, retention and deletion obligations.

## Acceptance evidence and publication

Retain sanitized F1–F4 pass/fail records, provider sandbox/live mode, ticket/message IDs, attachment/redaction evidence, environment and reviewer/timestamp in `../engineering/TESTING_STRATEGY.md`. Current truthful description: **proposed HelpDesk Lite pilot for one SaaS startup**. Do not call it built, WhatsApp-bot-enabled or delivered until real evidence and client acceptance exist. A public case study needs explicit consent, scrubbed ticket/customer data, licensed assets and real links; publish a curated draft, not this private handover bundle.

## Required decisions before contract

Name the acceptance owner; confirm roles/ownership/transitions, email/deep link, attachments/redaction/search, retention, supported environment, exclusions and tax; agree warranty/support/revision count, final IP/license terms and payment release criteria. Document unresolved limitations before acceptance instead of treating unchecked tasks as delivered.
