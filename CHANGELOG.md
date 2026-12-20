# Changelog

## 1.0.1 — review build

- Require an explicit job payload in enqueue requests while allowing JSON `null`.
- Validate the `Idempotency-Key` header length.
- Return HTTP 413 for oversized JSON request bodies.
- Record the exact verification status and outstanding environment-dependent checks.

## 1.0.0

- Initial production-minded distributed job processing platform implementation.


## 1.0.2-review (2026-12-19)

- Added service-layer validation for tenant identifiers, retry limits, idempotency keys, and scheduled execution dates.
- Expanded JobService unit coverage for invalid inputs and configured retry defaults.
- This review build is not certified as production-ready; see `docs/verification-status.md` for the exact verification boundary.


## 1.0.3 — security hardening review

- Added defensive response headers for the JSON API (no-sniff, frame denial, restrictive browser policy).
- Disabled HTTP caching for API and operational responses to reduce exposure of tenant-scoped data.
- Recorded the current verification evidence and environment blockers.
