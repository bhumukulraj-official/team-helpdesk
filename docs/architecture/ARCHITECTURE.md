# Architecture — HelpDesk Lite

Status: proposed minimal design for the ₹31,000 bounded pilot. No source code, migrations or runtime behavior is claimed to exist. Explicit decisions are in `ADR.md`.

## Deployment shape and modules

**One Next.js full-stack application with one email-provider integration.** Modules: identity/roles → article publishing/search → customer tickets/attachments → agent inbox/ownership/status/replies/internal notes → email update queue/status → optional WhatsApp deep link → audit/error handling. Every mutation passes server-side validation and business/role authorization. No WhatsApp bot or message-send API exists.

Data flow: article/ticket input → validation/visibility → persisted ticket/message → assignment/status transition → approved email job → provider status. Email work is queued with bounded retries; ticket transitions are synchronous and version-checked. A provider failure leaves visible retryable state and never false sent status.

## Conceptual data model and access

- `Article(id,businessId,title,body,visibility,status,publishedBy,publishedAt)` — Admin/authorized author read/write; Customer/anonymous read published public only.
- `Ticket(id,businessId,customerId,subject,status,ownerId,version,createdAt,updatedAt)` — Customer read/create own; Agent read/update assigned/queue; Admin read/write/reassign; Worker read.
- `TicketMessage(id,ticketId,authorId,visibility,body,attachmentKey,createdAt)` — Customer read/create public on own; Agent read/create public/internal; Admin read; Worker read. Internal notes are filtered server-side.
- `EmailUpdate(id,ticketId,eventId,templateVersion,recipient,providerMessageId,status,attempts,sanitizedError)` — Agent/Admin read/retry; Worker create/update. Unique ticket event + template version.
- `ProviderEvent(id,businessId,providerEventId,payloadHash,processedAt)` — Worker create; unique provider event ID where callbacks exist.
- `AuditEntry(actor,action,resource,timestamp,outcome)` — Admin read; service append. Redact attachment secrets and message bodies.

All entities carry stable IDs, business scope and created/updated timestamps. Foreign keys prevent cross-business/customer/ticket relationships. Attachments are private and referenced by key. Exact indexes/retention are implemented after HD-01 to HD-06 close.

## State flow and invariants

`open → assigned → waiting_customer → resolved → reopened_or_closed`

- Valid assignment: `open → assigned`; unassignment returns to `open` with an audit reason.
- Agent requests customer input: `assigned → waiting_customer`; customer reply returns to `assigned`.
- Agent resolution: `assigned|waiting_customer → resolved`; customer reopen within the approved window returns to `assigned`/`reopened_or_closed` per policy.
- Closure is terminal except an authorized reopen; every transition is version-checked and audited.
- Email failure does not roll back a valid ticket transition; it remains visible for retry.

Reject actions that do not apply to the current state and use version guards on competing assignment/status/reply mutations. Replaying an email event must not duplicate an external effect. No preview or article view changes ticket state.

## Security and privacy model

- Single-business scope. Every article, ticket, message, attachment and email query checks business and customer/role scope; public routes expose only published public articles.
- Use one maintained auth mechanism with secure sessions. Customers see only their own tickets; agents see permitted queues; admins manage roles/articles; worker cannot change ticket content/ownership.
- Store attachments privately with type/size checks and authorized downloads. Sanitize article/ticket rich text, validate email/deep-link targets and parameterize database access.
- Redact secrets in support content and logs. Record audit entries for publish, assignment, status, reply, email and denied attempts.
- Use synthetic tickets and email test mode until production approval. Agree retention/backup and provider terms before real customer data.

## Product-specific safety / design decisions

- Ticket ownership is separate from staff role; internal notes are never customer-visible.
- Email is the only outbound provider. The WhatsApp option is a validated deep link, not a bot.
- Secrets in support content are redacted from logs; no SLA guarantee is made.

These decisions are recorded with Status, Context, Decision and Consequences in `ADR.md`.
