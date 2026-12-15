# Contributing

Thanks for helping build ArcPay.

## Current status

ArcPay is an experimental project. The first milestone is QR generation and FamApp Gmail transaction observation—not a production payment gateway.

## Development principles

- Security and correctness take priority over speed.
- Keep payment requests separate from transaction observations and reconciliation records.
- Do not claim settlement based only on email, screenshots, UTR text or client input.
- Prefer small, reviewable changes with tests.
- Never add real transaction emails, personal data, credentials or secrets to the repository.

## Workflow

1. Open an issue describing the problem or proposed change.
2. Create a focused branch from `main`.
3. Add or update tests with the implementation.
4. Run formatting, lint, type-check, tests and dependency audit.
5. Open a pull request describing the change, security impact, test evidence and migration requirements.

## Pull request checklist

- [ ] Scope is clear and focused.
- [ ] Tests cover normal, invalid, duplicate and failure cases.
- [ ] No secrets or real personal/financial data are included.
- [ ] Input validation and authorisation are enforced where relevant.
- [ ] Logs do not expose sensitive values.
- [ ] Documentation and environment examples are updated.
- [ ] Payment-state changes preserve fail-closed behaviour.

## Commit messages

Use concise conventional prefixes such as `feat:`, `fix:`, `docs:`, `test:`, `security:`, `refactor:` and `chore:`.
