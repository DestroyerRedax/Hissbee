# Phase 01 — Foundation, Data Integrity, and Performance Baseline

## Goal

Create an independent Flutter project foundation and the local-first persistence boundary. No cloud SDK is activated in this phase.

## Build instructions

1. Create a clean Flutter project and a dependency manifest containing only the client, SQLite, secure-storage, crypto, device-authentication, notification, file, XLSX, PDF, and sharing packages required by the PRD.
2. Establish strict analysis options, formatting, test commands, secret scanning, and a CI workflow that runs on a supported desktop host.
3. Implement a `Money` value object using integer minor units only, parsing/formatting rules from PRD section 6.1, comparison, addition, and subtraction.
4. Implement secure unique ID generation and a clock abstraction for deterministic tests.
5. Implement database open/migration infrastructure with foreign keys enabled and schema versioning. Create tables/indexes described in PRD section 5.
6. Implement durable outbox writer and records. Its insertion must accept only `upsert`/`delete`, JSON-safe payloads, version 1, and a unique idempotency key.
7. Add repository interfaces only; do not let higher layers hold database handles.
8. Establish performance test harnesses for startup, write latency, and query timing on representative Android devices.

## Acceptance criteria

- No schema amount field uses REAL, DOUBLE, FLOAT, or a floating-point language type.
- Foreign-key constraints are verified as active in an integration test.
- A local mutation plus outbox enqueue rolls back completely if either write fails.
- A duplicate idempotency key fails predictably and does not create duplicate remote work.
- Schema and money boundary tests pass.

## Per-code-file recheck

Apply the mandatory Static, Behavioural, and Integration/Regression passes from PRD section 16 after every code file. The phase log must name the file, commands, assertions exercised, and pass/fail result. Do not begin another code file until all three pass.
