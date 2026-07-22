# Phase 04 — Import, Export, Security, and Device Services

## Goal

Implement sensitive data transfer, secure app lock, biometric capability checks, notification permissions, and local wipe protections.

## Build instructions

1. Implement an XLSX exporter that emits exactly the seven sheets and headers in PRD section 9.2, with active rows ordered by creation time then ID and every cell serialized as text.
2. Implement XLSX importer validation, dependency-safe transactional writes, replacement-by-ID semantics, accepted/duplicate/rejected accounting, per-record outbox enqueue, and receipt hashing.
3. Implement structured PDF summary only; prohibit it as an import source.
4. Implement transfer receipt records using base64url SHA-256 of exact file bytes.
5. Implement user-confirmed local wipe in prescribed child-before-parent order; preserve PIN material unless separately authorized.
6. Implement four-digit PIN validation, 32-byte random salt, PBKDF2-HMAC-SHA-256 at 210,000 iterations, 256-bit derived verifier, constant-time verification, durable five-failure/30-second policy, clear/reset handling, and biometric capability/authentication behaviour.
7. Implement device-level screenshot/app-switcher protections and action-triggered notification permission requests where supported.

## Acceptance criteria

- Export then import into a clean database restores all valid active records and relationships; deliberately malformed headers/rows yield correct rejected counts without partial commit.
- The transaction XLSX sheet has no encrypted PIN column.
- PDF output states it is not a complete restore archive.
- PIN record contains no raw PIN; tests confirm lockout and successful-reset semantics.
- Hash, imported counts, and export counts match actual bytes/rows.

## Per-code-file recheck

Apply every PRD section 16 pass after each code file. Security files require negative tests for malformed secure-storage values, timing-safe comparison path, unavailable biometric service, and platform exceptions. Transfer files require clean-install round-trip, malformed-workbook, and rollback tests.
