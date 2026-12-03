# Integration contract — Ticket email updates (HelpDesk-Lite)

Status: **proposed; email provider, sender identity, templates and delivery webhook not yet confirmed**. Owner: Client support lead + Studio lead. Close HD-03 before build.

| Item | Contract |
|---|---|
| Provider / direction | One approved email provider; outbound ticket-event update to the customer and inbound delivery/failure status where supported. No full WhatsApp bot; the optional WhatsApp deep link is only a rendered https URL. |
| Sandbox vs live | Provider sandbox/test sender and synthetic customers first; live only after sender/domain, templates and client approval. |
| Credentials / scopes | Server-side API key/SMTP secret reference with minimum send scope; rotate at handover. |
| Webhook/callback | Verify delivery webhook signature where supported, validate provider message ID and persist before acknowledging. |
| Idempotency | Unique ticket event + template version key; retry/callback cannot send a duplicate email update. |
| Failure / timeout | Provider denial, invalid recipient, timeout or rate limit leaves a visible retryable failure and no false sent status. Email failure does not roll back a valid ticket transition. |
| Retry | Bounded backoff for transient failures; permanent failures stop for support review. Manual retry reuses the same key. |
| Content safety | Only the approved template/recipient is used. Internal notes, attachments and secrets are excluded; the optional deep link contains no ticket secret. |
| Data limits | Message contains only approved ticket reference/status/reply fields. Logs and exports exclude provider secrets and unnecessary customer content. |
