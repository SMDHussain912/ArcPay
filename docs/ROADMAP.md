# ArcPay Development Roadmap

This roadmap is the working delivery plan. A phase is complete only when its acceptance criteria and tests pass.

## Phase 0 — Foundation and threat model

- [x] Define product scope, non-goals and initial architecture.
- [x] Define payment-observation vs reconciliation semantics.
- [x] Establish security and contribution policies.
- [ ] Select and document supported Node.js and package-manager versions.
- [ ] Add monorepo workspace configuration and lockfile.
- [ ] Add CI for formatting, linting, type-checking, tests and dependency audit.
- [ ] Add secret scanning and dependency update automation.

**Exit criteria:** clean install and CI run on a fresh checkout; no secrets in repository history.

## Phase 1 — UPI URI and QR module

- [ ] Implement a typed UPI payment URI builder.
- [ ] Validate payee address, payee name, amount, currency and reference.
- [ ] Encode query parameters safely.
- [ ] Generate SVG/PNG QR output locally; no external QR service.
- [ ] Add tests for special characters, decimal precision, invalid values and URI encoding.
- [ ] Document that payer apps may allow amount edits and display the account's registered beneficiary identity.

**Exit criteria:** deterministic, validated URI and QR generation with comprehensive tests. QR generation does not verify payment.

## Phase 2 — FamApp email parsing

- [ ] Build fixture-based parser from redacted, user-supplied FamApp samples.
- [ ] Classify incoming credit, outgoing debit, auto-save/internal movement, login alert and OTP/authentication email.
- [ ] Extract amount, currency, sender/payee, FamApp transaction ID, UTR (when present), message date and relevant references.
- [ ] Support missing or changed fields without inventing values.
- [ ] Add parser versioning, confidence and parse-error reporting.
- [ ] Reject unrelated mail and route unknown formats to review.
- [ ] Never treat a debit or auto-save email as a customer credit.

**Exit criteria:** tests cover every known template and malformed/unknown variants; no personal data in committed fixtures.

## Phase 3 — Gmail integration

- [ ] Implement OAuth2 consent using the minimum required Gmail read scope.
- [ ] Store refresh tokens encrypted at rest.
- [ ] Implement incremental mailbox sync with history cursor and safe recovery from expired cursors.
- [ ] Deduplicate by Gmail message ID and provider transaction identifiers.
- [ ] Add retry/backoff, rate-limit handling and sync health monitoring.
- [ ] Support push notifications only with a polling/reconciliation fallback; renew Gmail watches as required.
- [ ] Provide disconnect/revoke and data-retention controls.

**Exit criteria:** repeat syncs are idempotent; token revocation and API failures are handled safely.

## Phase 4 — Ledger and matching engine

- [ ] Design separate payment-request, email-observation, transaction and reconciliation records.
- [ ] Add unique constraints and database transactions for idempotency.
- [ ] Match only incoming credits.
- [ ] Compare exact minor-unit amount, currency, payee/account, reference and time window.
- [ ] Treat missing UTR, duplicate candidate, multiple candidate, partial amount and overpayment as exceptions.
- [ ] Do not mark an email observation as independently settled.
- [ ] Add operator review and append-only audit events.

**Exit criteria:** concurrency and replay tests prove that one observed transaction cannot pay multiple requests.

## Phase 5 — API and webhooks

- [ ] Create payment request endpoint with idempotency key.
- [ ] Expose payment request status without leaking account or transaction personal data.
- [ ] Add API-key hashing, rotation, scoped permissions and revocation.
- [ ] Sign webhooks with HMAC, timestamp and event ID.
- [ ] Add replay protection, retry policy and delivery logs.
- [ ] Rate-limit endpoints and validate all inputs.
- [ ] Publish OpenAPI documentation.

**Exit criteria:** integration tests cover auth failures, duplicate requests, webhook signature failures, replay and retries.

## Phase 6 — Operator dashboard

- [ ] Payment request list and detail.
- [ ] Transaction observation inbox.
- [ ] Exceptions and manual reconciliation queue.
- [ ] Gmail connection health and last sync.
- [ ] API key and webhook management.
- [ ] Audit log and data-retention controls.
- [ ] Responsive layout and accessible status indicators.

**Exit criteria:** all sensitive actions require authentication and are auditable.

## Phase 7 — Security and operational hardening

- [ ] Threat-model review and abuse-case testing.
- [ ] SAST, dependency audit, secret scan and container scan in CI.
- [ ] Authentication, authorisation, CSRF/CORS, SSRF and injection tests.
- [ ] Backup/restore and disaster-recovery test.
- [ ] Structured redacted logs, metrics and alerting.
- [ ] Rate limits, request size limits and secure headers.
- [ ] Independent security review before any production pilot.

**Exit criteria:** no unresolved critical/high findings; documented incident response and recovery.

## Phase 8 — Controlled pilot and future integrations

- [ ] Confirm account/provider terms and permitted collection use.
- [ ] Obtain legal and compliance review for the intended operating model.
- [ ] Establish independent reconciliation with an authorised account/provider.
- [ ] Pilot with test transactions and explicit manual approval.
- [ ] Add official provider/bank integrations only through authorised contracts and documented APIs.
- [ ] Reassess whether ArcPay may be described as a payment gateway or merchant payment service.

**Exit criteria:** written approval of the operating model, independent reconciliation, tested support process and security sign-off.

## Release rule

A phase cannot be called production-ready merely because the UI works or an email was received. Payment status, security controls, reconciliation and operational recovery must all be tested.
