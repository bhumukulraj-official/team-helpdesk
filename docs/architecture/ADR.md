# Architecture Decision Records — HelpDesk Lite

These records cover the ₹31,000 bounded pilot for one business, customer/agent/admin roles and email updates with an optional WhatsApp deep link.

## ADR-001 — Next.js full-stack application with one email integration

- **Status:** Accepted
- **Context:** The request mentioned a WhatsApp bot, but the approved pilot has email updates and an optional deep link. A full bot would add provider approval and conversation scope.
- **Decision:** Use one maintained Next.js full-stack application with server-side domain modules and one email-provider integration. Implement the WhatsApp option only as a validated deep link, not a bot or message-send API. Keep articles, tickets and replies in one codebase.
- **Consequences:** The pilot has one provider contract and no bot approval. The client must sign off the re-scope (HD-07). A full WhatsApp bot or omnichannel inbox requires a new ADR and scope/price review.

## ADR-002 — PostgreSQL for articles, tickets, messages and email status

- **Status:** Accepted
- **Context:** Tickets need ownership, lifecycle, public replies versus internal notes and customer separation. Email updates need idempotent status.
- **Decision:** Use PostgreSQL for `Article`, `Ticket`, `TicketMessage`, `EmailUpdate`, `ProviderEvent` and `AuditEntry`. Enforce business/customer scope, ticket version guards and a unique email idempotency key (ticket event + template version). Store attachments privately with type/size metadata and redact secrets from logs.
- **Consequences:** Ticket history and email evidence are auditable. The client must approve retention, attachment and redaction rules. Exact indexes/retention are set after HD-01 to HD-06 close.

## ADR-003 — Customer, agent and admin authorization

- **Status:** Accepted
- **Context:** Customers must only see their own tickets, agents work assigned tickets, and admins manage configuration. Ticket ownership is separate from staff role.
- **Decision:** Use one maintained authentication mechanism with secure sessions and business-scoped authorization. Customers access only their own tickets/public articles; agents access assigned tickets and permitted queues; admins manage roles/articles/reassignment. Worker may send approved email but cannot change ticket content/ownership. Internal notes are filtered server-side.
- **Consequences:** No public ticket list or anonymous ticket access is built. The client must own role provisioning/offboarding. A multi-brand or customer-organization model needs a new ADR and price.

## ADR-004 — Queued, idempotent email updates and safe deep links

- **Status:** Accepted
- **Context:** Email providers can time out after acceptance, and ticket events can repeat. The optional WhatsApp deep link must not leak ticket secrets or become an unapproved bot.
- **Decision:** Use a PostgreSQL-backed outbound email job with bounded exponential backoff and an idempotency key of ticket event + template version. Store provider status and sanitized errors. Render the optional WhatsApp deep link only from an allowlisted https target with non-sensitive text. Do not call a WhatsApp API.
- **Consequences:** Provider outages leave visible retryable email state. The operator reviews permanent failures. A full WhatsApp bot or additional channels requires new scope, provider approval and acceptance tests.
