# ArcPay Threat Model (Initial)

## Assets

- Gmail OAuth refresh/access tokens.
- UPI payee configuration and payment-request references.
- Transaction identifiers, UTRs and amounts.
- API keys and webhook signing secrets.
- Operator accounts, audit events and reconciliation decisions.
- Database backups and deployment secrets.

## Trust boundaries

1. Customer browser or app → ArcPay API.
2. ArcPay → Google OAuth and Gmail API.
3. Email provider content → FamApp parser.
4. Parser observations → matching and reconciliation engine.
5. ArcPay → merchant webhook receiver.
6. Operator dashboard → privileged API actions.
7. Application → database, queue and secret store.

## Threats and mitigations

| Threat | Mitigation |
|---|---|
| Forged or spoofed email | Verify provider metadata where available, strict sender/template rules, treat body as untrusted; require independent reconciliation for settlement |
| Duplicate email delivery | Gmail message ID and transaction identifier uniqueness; idempotent ingestion |
| Replayed webhook | HMAC signature, timestamp tolerance, event ID and receiver-side deduplication |
| Amount manipulation | Server-created payment request; integer minor units; exact matching |
| One credit matched twice | Database transaction, unique constraints and atomic state transition |
| Wrong transaction type | Explicit credit/debit/auto-save/reversal classification; only eligible credits enter matching |
| OAuth token theft | Least privilege, encryption at rest, access controls, rotation and revocation |
| API key leakage | Store hashes, scoped keys, one-time display, rotation and revocation |
| SQL injection | Parameterised queries and input validation |
| Brute force/DoS | Rate limits, request limits, backoff and monitoring |
| Sensitive data exposure | Data minimisation, redacted logs, encryption and retention controls |
| Privilege escalation | Role-based authorisation and audit logging |
| Parser drift | Versioned parsers, fixture tests, unknown-template quarantine and manual review |

## High-risk assumptions to validate

- FamApp email formats may change.
- Some notifications may omit UTR or other identifiers.
- Email delivery may be delayed, duplicated, reordered or missing.
- A notification is not authoritative proof of final settlement.
- UPI apps may allow payer edits to amount/reference fields.
- A personal wallet/account may not be authorised for commercial collections.
- Gmail API push notifications require renewal and a recovery/polling strategy.

## Security boundary

The initial system is an observation and reconciliation aid. It must not hold funds, initiate debits, impersonate a bank/PSP, or claim direct NPCI verification. Any move into merchant payment processing requires separate legal, compliance, provider and security review.
