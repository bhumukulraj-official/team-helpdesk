# Testing and acceptance — HelpDesk Lite

Status: **cases defined; execution not yet recorded**. Use approved synthetic articles, customers, agents and an email provider sandbox/test recipient. Every case needs fixture, environment, result, timestamp, reviewer and sanitized evidence.

## Feature acceptance cases

| ID | Feature | Pass case | Fail case |
|---|---|---|---|
| HD-F1-P / HD-F1-F | Publish/search articles | **Pass:** an authorized author publishes a valid article and permitted users find it with safe highlighted/search results. | **Fail:** invalid/unsafe article is rejected; drafts/private articles are not public; search failure is retryable; customer/agent cannot publish without authorization. |
| HD-F2-P / HD-F2-F | Open ticket | **Pass:** a verified customer creates a ticket with valid subject/body/attachment and sees the reference. | **Fail:** invalid attachment, over-limit text or failed save preserves safe fields and creates no partial ticket; anonymous/other-customer/cross-business access is denied; secrets are redacted from logs. |
| HD-F3-P / HD-F3-F | Agent inbox/ownership/replies | **Pass:** an agent is assigned, transitions status and posts a public reply/internal note; customer sees only the public thread. | **Fail:** invalid transition/stale version is rejected; customer cannot assign/change status/see notes; agent cannot access another business or admin functions; failed reply does not change status. |
| HD-F4-P / HD-F4-F | Email update + deep link | **Pass:** an approved ticket event sends one email with provider status and, if enabled, a validated non-sensitive WhatsApp deep link. | **Fail:** provider denial/timeout/rate limit leaves visible retry state and no false sent status; retry does not duplicate; worker cannot change ticket/template; no WhatsApp API is called. |

## State, permission and retry checks

- Verify every transition in `PILOT_SPEC.md` §"State and action rules", including unassign, customer reply, resolve, reopen and terminal close.
- Test ticket version conflicts on concurrent assignment/status/reply and confirm internal notes never leak to the customer.
- Replay the same ticket event and simulate email timeout after acceptance; confirm one logical email and consistent status.
- Verify the deep link is https, allowlisted and contains no ticket ID, token or sensitive text; disabled mode renders no link.

## Security and operational checks

- Customer cannot read another customer's ticket; agent cannot access another business; admin-only functions are enforced server-side.
- Attachments are private and type/size checked; logs/exports exclude secrets and unapproved support content.
- Staging smoke, backup restore and one representative article/ticket/reply/email verification are recorded before M3. Email sandbox versus live evidence is labelled.

## Release gate / evidence register

No unresolved critical/high security, cross-customer access or data-loss defect is accepted. The business owner approves F1–F4, roles/transitions, email/deep-link policy and exclusions. All current results are **NOT RUN**.

| Evidence item | Required record |
|---|---|
| Test execution | Test ID, fixture ID, environment, provider mode, result, timestamp and reviewer |
| Ticket evidence | Ticket/version, owner/status transition, public/internal message separation |
| Email evidence | Template/version, sanitized provider status, retry/idempotency and deep-link validation |
| Handover | Accepted limitations, retention owner and client signatory |
