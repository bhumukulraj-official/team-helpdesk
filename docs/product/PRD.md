# Product requirements — HelpDesk Lite

Status: proposed for client confirmation. Budget envelope: ₹31,000. BRD, per-feature behavior and open decisions: `PILOT_SPEC.md`.

## Business problem
SMBs can't afford Zendesk ₹2000/agent. The original business claims are supplied assumptions, not independently validated market statistics.

## Users and intended result
- **Business owner/operator:** SaaS Startup; approves settings, outputs and exceptions.
- **End user/data subject:** the customer, member, applicant, signer or other affected person where the workflow requires one. Exact permissions and consent are confirmed at kickoff; no public signup by default.

## Pilot functional requirements
1. **F1:** Publish searchable help articles.
2. **F2:** Let customers open support tickets.
3. **F3:** Provide agent inbox with status and replies.
4. **F4:** Send email updates with one optional WhatsApp deep link.

## Main user journey
The operator configures the approved inputs and provider sandbox → submits one eligible case → reviews the primary result → approves any external action → confirms the result/history. Human fallback remains available if an integration or model fails.

Domain lifecycle proposal: `open → assigned → waiting_customer → resolved → reopened_or_closed`.

## Acceptance and success evidence
- Demonstrate F1–F4 using client-approved synthetic fixtures and retain sanitized evidence in the handover checklist.
- Validate one normal case, one invalid input, one permission failure and one provider failure before go-live. See TESTING_STRATEGY.md for feature-specific checks.
- No unsupported claims of accuracy, legal/tax compliance, saved costs, revenue uplift or production performance. Agree numeric targets using a real representative pilot dataset before acceptance.
- For asynchronous actions, show queued/failed/retry state rather than an incorrect success message. No silent data loss or duplicate external action on a retried input.

## Dependencies and launch constraints
- Separate ticket ownership from staff role. Internal notes are never customer-visible.
- Redact secrets in support content and logs.
- The request's WhatsApp bot is explicitly re-scoped to one optional validated WhatsApp deep link; a full bot is a later priced phase and no WhatsApp API is called.
- The client supplies email provider/templates, roles, ticket transitions, article permissions and attachment/redaction rules (`PILOT_SPEC.md` §3).

## Non-functional baseline
Use HTTPS, server-side secrets, least-privileged role access, private attachments, input limits and audit trails for important writes. UI must expose empty/loading/error states, keyboard-accessible controls and mobile-readable primary screens. Baseline workload is one business and the explicit limits above, not an unlimited multi-tenant SaaS. Availability, response-time and recovery SLAs are not sold at this price.

## Decisions required before build
See `PILOT_SPEC.md` §3. HD-01 through HD-06 and HD-08 are unresolved build/acceptance blockers; HD-09 is a commercial gate. HD-07 records the proposed client re-scope from a WhatsApp bot to an optional deep link at ₹31,000.
