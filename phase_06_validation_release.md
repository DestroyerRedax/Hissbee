# Phase 06 — Full Verification, Performance Qualification, and Release Gate

## Goal

Prove correctness, data safety, performance, and operational readiness on supported build hosts and physical Android devices.

## Build instructions

1. Run formatter, static analyzer, unit tests, repository/database integration tests, parser corpus tests, migration tests, and export/import round-trip tests in CI.
2. Build debug and release artifacts on supported GNU/Linux, macOS, or Windows hosts; do not treat an Android-host terminal limitation as release verification.
3. Validate physical-device offline create/edit/delete/restore/wipe, PIN/biometric behaviour, screenshot protection, notification denial, parsing, reports, export/share, and clean-install restore.
4. Run cloud emulator/rule/rollback tests if and only if phase 05 has been activated.
5. Benchmark low- and mid-range Android devices. Compare cold start, record save, report query, 200-line parsing, archive export/import, and scrolling/interaction responsiveness with the phase-01 baseline. Investigate and resolve material regressions before release.
6. Produce release evidence: app version, device matrix, command outputs, test reports, transfer rehearsal hashes/counts, known limitations, privacy/consent approval, and rollback owner.

## Release blockers

- Any failing, skipped, or unavailable mandatory verification pass without an approved exception.
- Any use of floating-point financial storage/calculation.
- Any untested schema migration or failed clean-install restore.
- Firebase/Drive active without every phase-05 prerequisite.
- Any sensitive financial/PIN/raw-message data sent to analytics or crash reporting.
- Any performance regression beyond approved measured budgets.

## Per-code-file recheck and final audit

The three-pass protocol in PRD section 16 remains mandatory for every release-fix code file. At phase completion, independently re-run the full suite from a clean checkout/build directory and audit every PRD requirement against a test, source location, or verified operational record. Do not assert a numerical probability of error; ship only with traceable evidence that all required checks passed.
