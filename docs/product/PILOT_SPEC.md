# Pilot specification — HelpDesk Lite

Status: **Proposed for client confirmation**. Price: **₹31,000**. Buyer: SaaS Startup. This file supplies the BRD, FRD-level behavior and open-decision register. `PRD.md` remains the feature source; `SCOPE.md` remains the commercial boundary.

## 1. Business requirements (BRD)

### Business need and payer

SMBs cannot afford per-agent helpdesk pricing. The buyer is a SaaS startup owner/support lead. The buyer pays the studio **₹31,000**; tax treatment is unconfirmed. The client pays email/hosting and other provider fees directly.

### Current workflow and cost baseline

Today support requests arrive in a shared email/chat thread, agents copy answers repeatedly and ownership is tracked informally. Cost sits in agent time, repeated replies, slow handovers and per-agent helpdesk subscriptions. Before M1, confirm ticket volume, first-response/reopen baseline, handling minutes and current per-agent spend; no response-time or cost-saving target is claimed.

### Jobs to be done

1. Publish searchable help articles.
2. Let customers open support tickets.
3. Give agents an inbox with ownership, status and replies.
4. Send email updates with one optional WhatsApp deep link.

### Client-showable outcome

A customer finds an article or opens a ticket, an agent owns and replies through a visible lifecycle, and the customer receives an email update with an optional WhatsApp deep link. Ticket ownership is separate from staff role, support content is redacted, and no full WhatsApp bot is implied.

### Constraints and assumptions

- One business, customer/agent/admin roles, one email provider and one production environment. No Intercom replacement, full WhatsApp chatbot, omnichannel contact center or SLA guarantee.
- The request's “WhatsApp bot” wording is explicitly re-scoped to one optional WhatsApp deep link, subject to client sign-off (HD-07). A full bot is a later priced phase.
- The client supplies email provider/templates, roles, ticket ownership/transitions, article permissions, attachment/secret redaction and the bot-versus-deep-link decision.
- Success means F1–F4 pass, permissions and ownership hold, email failures are visible and the client signs off the evidence.

## 2. FRD-level behavior

### Roles and permissions

- **Customer:** reads published articles, opens/views own tickets, replies and receives updates. Cannot see other customers' tickets or internal notes.
- **Agent:** works assigned tickets, changes status, replies and adds internal notes; cannot manage admins or publish articles unless also authorized.
- **Admin:** manages agents/roles, article publishing and configuration; may reassign tickets.
- **Worker/service:** sends approved email updates and records provider status; cannot change ticket content/ownership.
- **Anonymous/public:** may read published public articles only; no ticket access.

### F1 — Publish searchable help articles

- **Actor:** Admin/authorized author publishes; customer/anonymous reads public articles.
- **Input:** title, body, category/visibility and publish action.
- **Output:** searchable published article with safe rendered content.
- **Validation:** title/body required and length-limited; safe rich text; visibility is explicit; search query is bounded and escaped.
- **Empty state:** no published articles shows a truthful empty search and an admin create action.
- **Error state:** invalid article or search failure shows a retryable error and does not expose drafts.
- **Permission failure:** customer/agent cannot publish unless authorized; private/draft articles are not public.

### F2 — Customer opens a support ticket

- **Actor:** Customer.
- **Input:** subject, description, optional attachment and contact identity.
- **Output:** `Ticket` in `open` state with a customer-visible reference and initial message.
- **Validation:** subject/body/attachment type/size limits; safe text; customer identity is verified; secrets in content are redacted from logs.
- **Empty state:** no tickets shows an empty customer list and a create action.
- **Error state:** invalid input/attachment or failed save preserves safe fields and shows a retryable error.
- **Permission failure:** anonymous/other customer cannot create into or read another customer's ticket; cross-business access is denied.

### F3 — Agent inbox, ownership, status and replies

- **Actor:** Agent/Admin.
- **Input:** assignment, status transition, public reply or internal note.
- **Output:** updated ticket owner/status and a threaded message with actor/timestamp.
- **Validation:** transitions follow `open → assigned → waiting_customer → resolved → reopened_or_closed`; ownership is separate from role; internal notes are never customer-visible.
- **Empty state:** no assigned tickets shows an empty inbox and filters.
- **Error state:** invalid transition/stale version is rejected and reloaded; failed reply save does not change status.
- **Permission failure:** agent cannot access another business's tickets or admin functions; customer cannot assign/change status/see internal notes.

### F4 — Email updates with optional WhatsApp deep link

- **Actor:** worker sends; agent/admin triggers through an approved ticket event.
- **Input:** ticket event, approved email template/version, recipient and optional WhatsApp deep-link target.
- **Output:** `EmailUpdate` with provider message ID/status and the rendered deep link if enabled.
- **Validation:** only approved templates/recipients are used; the deep link is a validated https URL and contains no ticket secrets; idempotency key is ticket event + template version.
- **Empty state:** no eligible ticket event means no email action.
- **Error state:** provider denial/timeout/rate limit leaves a visible retryable failure; no false sent status.
- **Permission failure:** worker cannot change ticket/template; customer cannot trigger staff updates; cross-business send is denied.

### State and action rules

`open → assigned → waiting_customer → resolved → reopened_or_closed`

- Valid assignment: `open → assigned`; unassignment returns to `open` with an audit reason.
- Agent requests customer input: `assigned → waiting_customer`; customer reply returns to `assigned`.
- Agent resolution: `assigned|waiting_customer → resolved`; customer reopen within the approved window returns to `assigned`/`reopened_or_closed` per policy.
- Closure is terminal for the pilot except an authorized reopen; every transition is version-checked and audited.
- Email failure does not roll back a valid ticket transition; it remains visible for retry.

## 3. Open decisions

| ID | Decision | Owner | Status | Build/acceptance impact |
|---|---|---|---|---|
| HD-01 | Customer/agent/admin roles, article visibility and ticket ownership rules | Client support lead | **Open — blocker** | Blocks F1–F4 and M1 |
| HD-02 | Ticket transitions, reopen window, assignment and internal-note semantics | Client support lead | **Open — blocker** | Blocks F3 |
| HD-03 | Email provider, sender identity, templates and retry/status semantics | Client support lead + provider | **Open — blocker** | Blocks F4 |
| HD-04 | WhatsApp deep-link target, text and whether it is enabled | Client support lead | **Open — blocker** | Blocks F4; full bot is later |
| HD-05 | Attachment types/size, secret redaction and support-content retention | Client support lead | **Open — blocker** | Blocks F2 security acceptance |
| HD-06 | Article search fields/ranking and public/private visibility | Client support lead | **Open — blocker** | Blocks F1 |
| HD-07 | Request wording re-scoped from WhatsApp bot to optional deep link at ₹31,000 | Studio lead + Client owner | **Resolved for this pilot, client sign-off required** | Written in PRD/SCOPE/request; full bot later |
| HD-08 | Named acceptance signatory and representative article/ticket fixtures | Client owner | **Open — blocker** | Blocks M2/M3 |
| HD-09 | Tax treatment, revisions, warranty/support and IP terms | Studio lead + Client owner | **Open — commercial gate** | Blocks quote/contract |

Unresolved role, transition, email, deep-link, redaction and acceptance-owner items must be closed before a development prompt is treated as build-ready.
