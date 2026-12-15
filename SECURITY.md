# Security Policy

## Project status

ArcPay is an experimental payment-request and transaction-observation project. It is not production-ready and must not be used to custody, route or settle funds.

## Reporting a vulnerability

Do not open a public issue for an exploitable vulnerability. Use GitHub's private vulnerability reporting feature for this repository if enabled, or contact the maintainers privately through a verified channel. Include reproduction steps and impact, but never include real credentials, OAuth tokens, full transaction emails, UPI IDs or unredacted financial data.

## Security requirements

### Secrets and credentials
- Never commit `.env`, OAuth client secrets, refresh tokens, API keys, webhook secrets, private keys or production credentials.
- Use environment variables or a managed secret store.
- Encrypt OAuth refresh tokens at rest; restrict and rotate the encryption key.
- Redact secrets and personal/financial data from logs and error messages.
- Revoke exposed credentials immediately and assess repository history, not just the current file.

### Gmail
- Use OAuth2, not mailbox passwords or app-password scraping.
- Request the narrowest Gmail read scope that supports the feature.
- Validate the OAuth state parameter and use secure redirect URI allowlists.
- Treat email headers and bodies as untrusted input.
- Restrict processing to configured sender identities and expected templates, but do not treat sender display names alone as proof of authenticity.
- Deduplicate messages and handle expired history cursors safely.
- Provide token revocation, mailbox disconnect and data deletion controls.

### Payments and transaction observations
- Never accept a browser/client assertion or screenshot as payment proof.
- Never treat an email notification or extracted UTR as independent settlement confirmation.
- Only incoming credit observations may be candidates for matching.
- Debit, auto-save, reversal, refund and unknown message types must not satisfy a payment request.
- Enforce amount and currency matching using integer minor units.
- Make transaction ingestion idempotent with database constraints and transactions.
- Ambiguous, missing-identifier, duplicate and mismatched records must fail closed into manual review.
- Never let one transaction observation satisfy multiple payment requests.

### API and webhooks
- Hash API keys at rest; show raw keys only once at creation.
- Scope, expire, rotate and revoke API keys.
- Enforce authentication and per-resource authorisation.
- Validate request bodies and impose request-size limits.
- Use parameterised queries.
- Sign webhooks using HMAC over a canonical payload and timestamp; include event IDs and reject replays.
- Rate-limit public endpoints and protect operator endpoints.
- Use HTTPS in deployed environments.

### Data protection
- Collect only fields needed for matching and audit.
- Avoid storing full email bodies after parsing unless there is a documented need and retention policy.
- Encrypt sensitive data at rest and in transit.
- Define retention, deletion, backup and access-audit policies before pilot use.
- Never commit real email fixtures. Use synthetic or fully redacted fixtures.

## Before every release

- Run tests, type checks, lint and dependency audit.
- Run secret scanning and static analysis.
- Review new OAuth scopes and environment variables.
- Review database migrations and access-control changes.
- Confirm no sensitive values appear in logs, screenshots, test snapshots or build artifacts.
- Document known risks and rollback steps.

## Severity handling

Critical and high-severity issues block release until fixed or explicitly mitigated and reviewed. A successful build is not evidence that payment reconciliation is correct.
