# Cost — HelpDesk Lite

Provisional budget for build. No quote has been issued to a client, and no payment has been recorded.

- Pilot label: bounded pilot MVP
- Total: ₹31,000
- Total in paise for payment APIs: 3100000
- Tax: unconfirmed. Treat the figure as the development amount only.
- Client pays hosting, domains, AI usage, storage, SMS/WhatsApp, telephony, API subscriptions and payment transaction fees directly.

## Line items
Quote line items on the studio API use rupees.

| Work package | Rupees | Paise |
|---|---:|---:|
| Brief, prototype and provider feasibility | ₹6,200 | 620000 |
| Implement the approved pilot workflow | ₹17,050 | 1705000 |
| Acceptance tests and defect corrections | ₹4,650 | 465000 |
| Deployment instructions and handover | ₹3,100 | 310000 |
| **Total** | **₹31,000** | **3100000** |

## Payment schedule
- Advance, on accepted quote: ₹15,500 (1550000 paise)
- Final, on the agreed review gate: ₹15,500 (1550000 paise)
- Payments are separate from the M1–M3 delivery gates.

## Left out of this price
Intercom replacement, full WhatsApp chatbot, omnichannel contact center, SLA guarantee. Also excluded: native mobile apps, enterprise multi-tenancy unless explicitly scoped, data migration, 24/7 support, custom hardware, penetration-test certification and full legal/tax compliance certification.

## Still open before a quote is sent

| Item | Owner | Status | Due gate / build impact |
|---|---|---|---|
| HD-01 roles/article visibility/ticket ownership | Client support lead | Open — blocker | M1; blocks access |
| HD-02 ticket transitions/reopen/assignment/internal notes | Client support lead | Open — blocker | M1; blocks tickets |
| HD-03 email provider/sender/templates/retry/status | Client support lead + provider | Open — blocker | M1; blocks email |
| HD-04 WhatsApp deep-link target/text/enablement | Client support lead | Open — blocker | M1; blocks deep link |
| HD-05 attachment limits/secret redaction/retention | Client support lead | Open — blocker | M1; blocks attachment security |
| HD-06 article search fields/ranking/visibility | Client support lead | Open — blocker | M1; blocks articles |
| HD-08 acceptance signatory and article/ticket fixtures | Client owner | Open — blocker | M2/M3; blocks acceptance |
| HD-07 request wording re-scoped from WhatsApp bot to optional deep link at ₹31,000 | Studio lead + Client owner | Resolved for this pilot, client sign-off required | Written in PRD/SCOPE/request; full bot later |
| HD-09 tax inclusive/exclusive, revisions, contract signature, quote validity, warranty, support, cancellation and IP | Studio lead + Client owner | Open — commercial gate | Blocks quote/contract |
