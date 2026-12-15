# ArcPay

**Self-hosted UPI payment-request, transaction-observation and reconciliation platform.**

ArcPay is an open-source engineering project exploring low-cost UPI checkout workflows. Its first integration is a Gmail-based FamApp transaction observer: a customer pays to an account configured by the operator, FamApp sends a transaction email, and ArcPay parses and matches that notification to a pending payment request.

> **Status: Planning / foundation. Not production-ready.**
>
> ArcPay is not currently a payment gateway, payment aggregator, bank, PSP, or settlement provider. It does not move, hold, route, or settle funds. An email notification is an observation, not independent proof of final settlement. Do not use this prototype to fulfil high-value or time-critical orders automatically.

## Goals

- Generate UPI payment URIs and dynamic QR codes for payment requests.
- Connect a mailbox through Gmail OAuth2 with least-privilege access.
- Parse FamApp credit, debit, auto-save, security and authentication notifications.
- Maintain an append-only transaction-observation ledger with duplicate protection.
- Match incoming observations to payment requests using amount, reference, UTR and time windows.
- Expose authenticated APIs and signed webhooks to integrated applications.
- Provide a dashboard for payment requests, observed transactions, reconciliation and audit history.
- Keep the system modular so authorised merchant/provider integrations can be added later.

## Non-goals

- No UPI network access or direct NPCI transaction-status lookup.
- No claim that a UTR or FamApp transaction ID can be verified through a public universal API.
- No custody, pooling, splitting, forwarding or settlement of customer funds.
- No public merchant onboarding or payment-aggregation service until the required legal, banking and provider arrangements have been established.
- No automatic "paid" decision based only on a client screenshot, QR scan, email subject, or untrusted email content.

## Initial architecture

```text
Customer checkout
      |
      v
ArcPay API ---- Payment request store
      |                 |
      v                 v
UPI URI + QR       Matching engine
                        ^
                        |
Gmail API -> mailbox poll/push -> parser -> observation ledger
                        |
                        v
               Reconciliation queue
                        |
                        v
                Signed webhooks
                        |
                        v
                Merchant application
```

### Planned stack

- TypeScript + Node.js
- Express API
- PostgreSQL
- React + Vite dashboard
- Gmail API + OAuth2
- QR generation with the `qrcode` package
- Zod request validation
- Vitest for unit/integration tests
- Docker for repeatable local development

Technology choices may be revised during implementation when security or operational evidence supports it.

## Payment state model

A payment request and an observed bank/wallet transaction are different records.

Suggested request states:

- `created`
- `awaiting_payment`
- `payment_observed`
- `reconciliation_required`
- `reconciled`
- `expired`
- `cancelled`
- `exception`

An email parser may create a transaction observation. It must not silently promote an observation to independently reconciled settlement. Missing UTRs, ambiguous matches, duplicate notifications, amount mismatches and outgoing transactions must go to an exception/manual-review path.

## Repository layout (target)

```text
apps/
  api/          # HTTP API, auth, payment requests, webhooks
  dashboard/    # Operator dashboard
packages/
  core/         # Domain types, state machine, matching rules
  famapp-mail/  # FamApp email parser and Gmail adapter
  upi/          # UPI URI and QR generation
docs/
  ARCHITECTURE.md
  ROADMAP.md
  THREAT_MODEL.md
  SECURITY.md
```

The layout is a target, not a claim that these applications already exist.

## Security principles

- OAuth2 least privilege; never ask for or store a Gmail password.
- Keep secrets out of Git, logs, screenshots and error responses.
- Encrypt refresh tokens at rest and restrict access to the encryption key.
- Verify Gmail message authenticity using provider metadata and trusted sender rules; treat message content as untrusted input.
- Use parameterised database queries and strict schema validation.
- Use unique constraints for provider message IDs and transaction identifiers where available.
- Make webhook delivery signed, timestamped, retryable and replay-resistant.
- Rate-limit public endpoints and enforce authentication/authorisation on operator endpoints.
- Maintain audit logs without storing unnecessary personal or financial data.
- Fail closed on ambiguous or incomplete payment matches.
- Run dependency, secret and static-analysis checks in CI.

See [SECURITY.md](SECURITY.md) and [docs/THREAT_MODEL.md](docs/THREAT_MODEL.md).

## Development status

See [docs/ROADMAP.md](docs/ROADMAP.md) for phased delivery and acceptance criteria.

No real customer funds should be collected through ArcPay until the account use, merchant arrangement, applicable regulatory obligations, privacy controls and operational reconciliation process have been reviewed and approved.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Security issues should be reported privately; do not publish credentials, transaction emails or personal financial data in GitHub issues.
