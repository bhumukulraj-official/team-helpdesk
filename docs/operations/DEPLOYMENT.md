# Deployment, integrations and operations — HelpDesk Lite

Status: **proposed runbook, not a record of an existing deployment**. No source repository, host, email provider, database, attachment storage or production URL exists yet. Runtime: one Next.js full-stack application with one email-provider integration, a bounded email worker and PostgreSQL. Exact commands and variable names below are proposed and must be pinned to the implementation at M1.

## Client-owned prerequisites

- One Node.js-supported host/managed Next.js environment with HTTPS, one PostgreSQL database and private attachment storage.
- One approved email provider/sender identity with templates and delivery/status access (HD-03). No WhatsApp API is required for the optional deep link.
- Client support lead supplies customer/agent/admin roles and article visibility/ticket ownership (HD-01), ticket transitions/reopen/assignment/internal-note semantics (HD-02), email provider/templates/retry/status (HD-03), WhatsApp deep-link target/text/enablement (HD-04), attachment types/size/secret redaction/retention (HD-05), article search/ranking/visibility (HD-06), representative fixtures and acceptance signatory.
- The client pays email, hosting and storage fees directly. No full WhatsApp bot or omnichannel account is required.

## Provider-specific readiness

Close HD-01 to HD-06 before activation. Verify `../architecture/INTEGRATION_CONTRACT_EMAIL.md` in sandbox/test mode: sender/template, delivery callback and failure retry. Confirm internal notes never reach customers, attachments are private and the optional deep link contains no ticket secret. An email failure must remain visible without rolling back a valid ticket transition.

## Environment separation

Use separate synthetic development, staging and production businesses, databases, email senders and attachment prefixes. Proposed configuration names (final names are implementation-defined and must appear in a redacted `.env.example`):

- `APP_ORIGIN`, `DATABASE_URL`, `SESSION_SECRET` — application origin, PostgreSQL and customer/agent/admin sessions.
- `ARTICLE_SEARCH_CONFIG`, `ARTICLE_VISIBILITY_DEFAULT`, `TICKET_TRANSITION_RULE`, `TICKET_REOPEN_WINDOW` — approved content/ticket behavior.
- `ATTACHMENT_STORAGE_DIR` or `ATTACHMENT_BUCKET`, `ATTACHMENT_MAX_BYTES`, `ATTACHMENT_ALLOWED_TYPES`, `SUPPORT_CONTENT_REDACTION` — private attachments and redaction.
- `EMAIL_PROVIDER`, `EMAIL_API_BASE_URL`, `EMAIL_API_KEY`, `EMAIL_SENDER`, `EMAIL_TEMPLATE_VERSION`, `EMAIL_WEBHOOK_SECRET`, `EMAIL_MAX_ATTEMPTS` — approved email path.
- `WHATSAPP_DEEP_LINK_ENABLED`, `WHATSAPP_DEEP_LINK_BASE_URL` — optional validated https deep link only.
- `TICKET_RETENTION_DAYS`, `BACKUP_RETENTION_DAYS`, `LOG_LEVEL` — retention, recovery baseline and sanitized logging.

Never commit customer tickets/attachments, internal notes, email keys or session secrets. Use synthetic articles/tickets until production retention/access is approved.

## Proposed commands and deployment sequence

1. Pin Node.js and dependencies in the lockfile. Install with `npm ci`, run checks with `npm test` and build with `npm run build`.
2. Provision PostgreSQL and private attachment storage. Back up before migration, then apply the controlled migration (proposed `npx prisma migrate deploy`). Restrict network, database and storage access.
3. Deploy staging with `npm run start` behind HTTPS and start the proposed email worker with `npm run worker`. Configure the email sandbox webhook with signature verification where supported. Run F1–F4 smoke and failure cases: private article exposure, cross-customer ticket, invalid transition/internal note leak, unsafe attachment and failed email.
4. Verify article search/visibility, ticket ownership/status/replies, internal-note isolation, attachment access, email provider status and optional deep-link safety. Replay ticket-event emails and confirm no duplicate update; confirm email failure does not roll back the ticket.
5. Deploy production only after client approval. Record version, migration, article/ticket/template versions and smoke result. Keep the previous release for rollback; schema rollback may require a forward fix or restore.

## Backups, retention and recovery ownership

The client support lead/technical contact owns database/attachment backups, email account recovery and support-content retention. Proposed baseline until HD-05/HD-08 close: daily encrypted PostgreSQL and private-attachment backups with seven daily copies, stored separately from production credentials. Restore at least one isolated sample before M3 and after material schema changes. Article/ticket/attachment/email retention and deletion require written agreement. Recovery point/time and acceptable data loss are not sold as an SLA.

## Monitoring and cost control

Observe ticket transition/reply errors, attachment access/storage growth, email failures/old jobs, article search errors, database health and backup age. Alert through one client-approved channel without ticket contents/attachments or secrets. Track email/hosting/storage usage against the approved cap and pause sends on repeated permanent failure or budget exhaustion.

## Minimal incident runbook

- **Email outage/expired credential:** pause sends, preserve queued updates, rotate/re-authorize and replay idempotently; verify no duplicate emails and no ticket rollback.
- **Ticket/internal-note exposure:** revoke affected sessions/attachment access, stop public sharing, preserve sanitized evidence and notify the support lead under the approved response process.
- **Incorrect ticket transition/ownership:** pause affected mutations, preserve audit evidence, correct the rule and reconcile impacted tickets with agents.
- **Bad deploy/migration:** stop worker/writes, compare version/migration, roll back only if schema-compatible; otherwise forward-fix or restore with approval.

Support contact, production URL, actual commands, health path, observability destination and recovery test results are required at handover and currently **not supplied**.
