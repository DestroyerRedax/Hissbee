# Phase 05 — Firebase, Google Authentication, and Google Drive (Gated)

## Goal

Add cloud capability only after the explicit activation gate is approved. Until then, retain an explicit unavailable implementation and continue local-only operation.

## Preconditions

Environment-separated Firebase configuration; Google OAuth credentials; Firebase Security Rules; Firebase emulator setup; App Check plan; approved consent/privacy wording; Google Drive least-privilege scope decision; backup/restore, conflict, and rollback test plans.

## Build instructions

1. Implement Google Sign-In through Firebase Authentication and derive ownership solely from verified Firebase user IDs.
2. Implement Firestore document paths scoped to user ID and Security Rules that prevent cross-user reads/writes.
3. Implement a sync transport that consumes local outbox rows, uses idempotency, records retry metadata, acknowledges only confirmed remote success, and never blocks local mutation.
4. Apply remote changes into SQLite before local readers receive them.
5. Implement explicit conflict records and only keep-local, keep-cloud, or duplicate-as-new resolutions; prohibit automatic financial field merging.
6. Implement Google Drive as versioned XLSX backup/restore only. It must authenticate with least privilege, validate before restore, and never act as the live-sync database.
7. Keep Firebase Storage limited to explicitly approved attachments and use the same ownership/security boundaries.

## Acceptance criteria

- Emulator tests prove owner isolation and rule denial for another user.
- Offline edits survive restart and later synchronize exactly once per idempotency key.
- Forced conflict tests prove no silent field merge.
- Drive restore rejection/rollback tests prove local data is not silently overwritten.
- Any missing precondition leaves the capability explicitly unavailable while local operations remain fully usable.

## Per-code-file recheck

Run all three PRD section 16 passes after every code file. Integration passes must include Firebase Emulator and Google OAuth/Drive mock or test-environment coverage; no cloud code file passes on unit tests alone.
