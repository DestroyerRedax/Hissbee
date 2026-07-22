# Hisabee Rebuild — Product Requirements Document

## 1. Document purpose

This document defines an independent rebuild of a local-first Bangladesh accounting application. It is a behavioural and engineering specification, not a reference implementation and not a user-interface specification. Do not copy code, assets, layouts, navigation, labels, theme tokens, or component structures from any previous application. Build a new codebase from the requirements below.

This document intentionally excludes screen design, button placement, visual hierarchy, colours, cards, and other UI/UX direction. The implementation must nevertheless provide accessible, responsive, low-latency interaction through its own independently designed presentation layer.

## 2. Product boundary

The product records and calculates:

- personal receivables and payments;
- business accounts and business entries;
- multiple transaction profiles and their mobile-financial-service/bank transactions;
- expenses and reminders;
- local reports;
- import/export archives;
- local security and future cloud replication.

The system is local-first. A successful save always means the local database transaction has committed. Network availability, authentication, cloud replication, or backup availability must never become a prerequisite for creating, editing, deleting, reporting on, or exporting local records.

## 3. Non-negotiable engineering principles

1. Use integer minor currency units everywhere. One Bangladeshi taka equals 100 poisha. Never store, calculate, aggregate, compare, serialize, or query a financial value as a floating-point number.
2. All mutation paths must be atomic: the local entity change and its durable sync-outbox operation are committed in one database transaction.
3. Read application data from local repositories only. Cloud services may replicate data but must not become the immediate read/write path.
4. Use soft deletion for operational records. A soft-deleted record is excluded from active lists, totals, reports, and export snapshots.
5. Preserve stable, globally unique record identifiers across export/import and cloud replication.
6. Do not send PINs, biometric material, raw pasted messages, phone numbers, financial amounts, or exported archives to analytics/crash reporting.
7. Implement all data access behind repository interfaces; presentation/business orchestration must not issue raw SQL.

## 4. Required technology stack

### 4.1 Client

- Flutter and Dart, current stable versions compatible with the selected Android target.
- Riverpod (or an equivalently testable, unidirectional dependency/state container) for dependency injection and state observation.
- Declarative route management may be used, but routing is out of scope for this PRD.
- `intl` for locale-aware display formatting only; monetary arithmetic remains integer-based.

### 4.2 Persistence and device services

- SQLite through a maintained Flutter SQLite binding for Android; enable foreign-key enforcement for every connection.
- A web-compatible SQLite layer only if a web target is intentionally supported.
- Secure device storage for the PIN verifier and PIN-attempt state.
- Platform biometric authentication API.
- Local notification permission/service for reminders.
- File selection, temporary/document storage, and system share APIs for transfers.

### 4.3 Transfer and security libraries

- XLSX reader/writer capable of preserving exact sheet names, header order, and values as text.
- PDF generator for a structured human-readable summary.
- SHA-256 implementation for transfer receipt hashes.
- Cryptography library supporting PBKDF2-HMAC-SHA-256 and cryptographically secure random bytes.

### 4.4 Future cloud stack

- Firebase Authentication for user ownership and Google sign-in.
- Cloud Firestore for replicated operational records.
- Firebase Storage only when attachment replication is approved.
- Google Drive API for versioned backup/restore archives only.

Do not add Firebase or Google Drive dependencies, credentials, or runtime activation until the conditions in section 14 are completed.

## 5. Canonical data model

All timestamps are integer microseconds since Unix epoch. Local calendar dates are ISO `YYYY-MM-DD` strings. Amount fields ending in `_minor` are signed only where explicitly stated; operational amount fields must be positive integers.

### 5.1 Metadata

`app_metadata(key TEXT PRIMARY KEY, value TEXT NOT NULL)` stores non-financial local state. `active_profile_id` identifies the currently selected active profile.

### 5.2 Personal entries

Fields: `id`, `direction` (`receive` or `pay`), `name`, `normalized_name`, optional `phone`, optional `normalized_phone`, `amount_minor`, `note`, `local_date`, `category`, optional `attachment_ref`, `created_at`, `updated_at`, optional `deleted_at`.

Validation: name trimmed length 1–80; Bangladesh phone, if supplied, normalizes by removing spaces/hyphens and must match `^(?:\\+?8801|01)[3-9]\\d{8}$`; amount must be greater than zero; note maximum 300 characters; category trimmed length 1–24.

### 5.3 Business accounts and entries

Account fields: `id`, category (`bkash`, `nagad`, `rocket`, `bank`, `cash`, `flexiload`), `title`, optional `number`, `opening_minor`, `closing_minor`, timestamps, optional deletion timestamp. Only one active account of category `cash` may exist.

Entry fields: `id`, `account_id`, direction (`send` or `receive`), `name`, optional `phone`, positive `amount_minor`, note, local date, category, optional attachment reference, timestamps, optional deletion timestamp. The referenced account must be active when an entry is saved. Account/entry names are 1–80 characters; entry note is at most 300 characters; entry category is at most 24 characters.

Deleting an active business account soft-deletes all its active entries in the same transaction and queues cloud deletion work for both account and each linked entry. Restoring an account restores its deleted linked entries and queues upsert work for all restored records.

### 5.4 Profiles and transactions

Profile fields: `id`, `name`, optional non-financial metadata value, timestamps, optional deletion timestamp. Name must be 1–80 characters. The first saved profile becomes the active profile if no active profile exists. At least one active profile must remain. If a profile with active transactions is deleted, all such transactions must first be reassigned to another valid active profile in the same transaction; each reassigned transaction receives a queued upsert operation.

Transaction fields: `id`, `profile_id`, optional display party, optional phone number, positive `amount_minor`, optional encrypted transaction PIN, local date, optional `HH:MM` local time, method (`bkash`, `nagad`, `rocket`, `bank`, `flexiload`), direction (`received`, `gave`), optional raw source, timestamps, optional deletion timestamp. The referenced profile must be active. A `gave` transaction requires a non-empty phone number.

### 5.5 Expenses and reminders

Expense fields: `id`, positive `amount_minor`, category, note, local date, optional attachment reference, timestamps, optional deletion timestamp. Category is required and at most 24 characters; note is at most 300 characters.

Reminder fields: `id`, title, note, scope (`general`, `personal`, `business`, `transaction`, `expense`), due timestamp, repeat rule (`none`, `daily`, `weekly`, `monthly`), fired flag, enabled flag, timestamps, optional deletion timestamp. Title is 1–120 characters and note is at most 300 characters.

### 5.6 Durable synchronization state

`sync_outbox` fields: operation ID, entity type, entity ID, operation (`upsert`/`delete`), JSON payload, payload version, optional base version, unique idempotency key, attempt count, optional next retry timestamp, creation timestamp, optional acknowledgement timestamp.

`sync_conflicts` stores entity identifiers, local and remote JSON, reason, detection timestamp, optional resolution, and optional resolution timestamp.

`transfer_receipts` stores transfer ID, direction (`import`/`export`), format, filename, base64url SHA-256 file hash, schema version, accepted/duplicate/rejected counts, and creation timestamp.

## 6. Money and calculation rules

### 6.1 Money parsing and formatting

Convert entered taka text by trimming and removing commas. Accept exactly `-?digits` followed by an optional decimal point and one or two fractional digits. Pad a one-digit fractional part to two digits. Reject more than two fractional digits and non-numeric text. The supported absolute maximum is 999,999,999,900 minor units. Operational record validators subsequently reject zero and negative amounts.

Money addition and subtraction operate directly on integer minor units. Display formatting divides by 100 only for presentation and uses the taka symbol with two decimal digits.

### 6.2 Personal totals

- `received = SUM(amount_minor where direction = receive and deleted_at is null)`
- `paid = SUM(amount_minor where direction = pay and deleted_at is null)`
- `net = received - paid`
- `count = active personal entry count`

### 6.3 Business totals

- `opening = SUM(opening_minor for active business accounts)`
- `closing = SUM(closing_minor for active business accounts)`
- `sent = SUM(amount_minor where active business entry direction = send)`
- `received = SUM(amount_minor where active business entry direction = receive)`
- `entryCount = active business entry count`
- `profit = closing + sent - (opening + received)`

The profit equation above is authoritative and must not be replaced with an inferred conventional accounting formula.

### 6.4 Profile transaction totals

For one active profile:

- `received = SUM(amount_minor where direction = received and active)`
- `gave = SUM(amount_minor where direction = gave and active)`
- `net = received - gave`
- `count = active transaction count`

### 6.5 Expense total

For month `M`, use the half-open calendar interval `[first day of M, first day of M+1)`. `monthlyExpense = SUM(active expense amount_minor within interval)`.

### 6.6 Unified report

Report periods are inclusive date bounds. Reject `startDate > endDate`. Aggregate active Personal, active Business, and Transactions of the active profile only. Expenses are deliberately excluded.

- section net = section received − section paid
- total received = personal received + business received + transaction received
- total paid = personal paid + business paid + transaction gave
- overall net = total received − total paid
- record count = the three included section counts summed

## 7. Deterministic transaction-message parsing rules

Parsing is offline-only and never persists a parsed candidate by itself. An application workflow may save only a candidate that has passed the `canSave` rule below; it must retain the source message when required by the product policy.

### 7.1 Input limits and normalization

1. Replace CRLF and CR with LF.
2. Replace non-breaking spaces with ordinary spaces; replace en/em dashes with hyphen-minus.
3. Convert Bengali digits `০১২৩৪৫৬৭৮৯` to `0123456789` before every later rule.
4. Limit input to the first 32,000 normalized characters.
5. Split on LF and limit to the first 200 lines.
6. Split source blocks on blank lines; a block contains contiguous nonblank trimmed lines. Preserve its 1-based starting source line.
7. If either limit truncates input, add an explicit truncation warning. If nonblank input produces no candidates, add a no-recognized-transaction warning.

### 7.2 Candidate recognition

For every block, join lines with LF and inspect it. Discard the block only when amount, direction, number, and method are all absent. Otherwise make one candidate, including every missing/ambiguous-field warning.

**Direction.** Case-insensitively detect receive keywords: `receive`, `receives`, `received`, `credit`, `credited`, `deposit`, `deposited`, `cash-in`, `cash in`. Detect gave keywords: `send`, `sent`, `gave`, `debit`, `debited`, `cash-out`, `cash out`, `payment`. If both are present or neither is present, direction is unknown.

**Method.** First matching order: bKash, Nagad, Rocket, Flexiload, then Bank. Bank is selected when a bank name is recognized or the word `bank` is present.

**Phone number.** Scan in source order for `(?<!\\d)(?:\\+?88)?01[3-9][\\d -]{8,12}(?!\\d)`. Remove non-digits; if it begins `880`, remove the initial `88`; accept the first result matching `^01[3-9]\\d{8}$`.

**Bank name.** Recognize the first case-insensitive text matching an alphabetic name of 3–40 permitted characters ending in the word `Bank`. Use it only as party fallback when no phone number is found.

**Amount.** Use the last contextual match first: currency symbol `৳`, `bdt`, `tk`/`tk.`, or `amount` followed by an optional colon/equal sign and a valid nonnegative number with optional commas and one/two decimal digits. If none exists, use the last valid number followed by the same currency marker. Parse using the money rules and reject a nonpositive result. Do not guess an unlabelled number as money.

**Date.** Accept first valid ISO-like `20YY-MM-DD` or `20YY/MM/DD`; otherwise first valid day-first `DD-MM-20YY` or `DD/MM/20YY`. Reject calendar overflows by reconstructing and checking the year/month/day. A missing date uses the local calendar day at review time only.

**Time.** Recognize `H:MM`/`HH:MM` where hour is 0–23 and minute 00–59, with optional AM/PM. Convert 12 AM to 00 and PM hours below 12 by adding 12; store zero-padded 24-hour `HH:MM`.

### 7.3 Candidate validity, warnings, confidence

`canSave` is true only when amount is positive, direction exists, method exists, and any `gave` candidate has a phone number. A received transaction may use bank-name party fallback without a phone number.

Warnings are mandatory for absent/nonpositive amount, unclear direction, missing required sent number, unclear method, missing date, missing time, and bank-name fallback. Missing date defaults only after review; missing time must keep duplicate matching conservative.

Start confidence at 0.22. Add: positive amount 0.28; direction 0.16; phone number or bank name 0.12; method 0.10; date 0.07; time 0.05. Clamp to [0.0, 1.0]. Confidence never authorizes saving an invalid candidate.

## 8. Reminder schedule rules

Disabled reminders have no next due date. For a non-repeating reminder, return its due timestamp only if it is strictly after the supplied comparison timestamp. For repeating reminders, repeatedly advance until strictly after the comparison timestamp:

- daily: add one calendar day;
- weekly: add seven days;
- monthly: preserve time and select the same day number in the next month, clamping to that month’s final day (for example, 31 January advances to 28/29 February).

Unknown stored repeat values must be treated as `none`.

## 9. Export, import, and data-retention rules

### 9.1 Common export rules

Export only active records (`deleted_at is null`) in ascending `created_at`, then ascending `id`. Write an export receipt after the file is durably written. The receipt records SHA-256 of the exact bytes as base64url without a separate checksum file. Exported data is sensitive and may only be passed to a destination explicitly selected by the user.

### 9.2 XLSX round-trip archive

The XLSX archive is the complete round-trip format. Use exactly these sheet names, exact column order, and text cell values; do not localize, rename, reorder, omit, or add headers in schema version 1.

| Sheet | Exact columns |
|---|---|
| Personal | id, direction, name, normalized_name, phone, normalized_phone, amount_minor, note, local_date, category, attachment_ref, created_at, updated_at, deleted_at |
| Business Accounts | id, category, title, number, opening_minor, closing_minor, created_at, updated_at, deleted_at |
| Business Entries | id, account_id, direction, name, phone, amount_minor, note, local_date, category, attachment_ref, created_at, updated_at, deleted_at |
| Profiles | id, name, color_value, created_at, updated_at, deleted_at |
| Transactions | id, profile_id, display_party, number, amount_minor, local_date, local_time, method, direction, raw_source, created_at, updated_at, deleted_at |
| Expenses | id, amount_minor, category, note, local_date, attachment_ref, created_at, updated_at, deleted_at |
| Reminders | id, title, note, scope, due_at, repeat_rule, is_fired, is_enabled, created_at, updated_at, deleted_at |

`encrypted_pin` is deliberately not part of the transaction XLSX archive and must not be added silently.

### 9.3 XLSX import

Only XLSX is importable. For each known sheet that exists and has rows:

1. Its first row must match the exact expected header sequence for all required columns. A mismatch rejects every data row in that sheet.
2. A row with too few cells, an invalid required integer field, an absent/empty ID, or malformed conversion is rejected.
3. Empty cells become null. Integer columns must parse as integers. Other cells are read as text.
4. Determine duplicate status by whether an existing local row has the same ID before the write.
5. Insert or replace the row by ID. Existing IDs count as duplicates; absent IDs count as accepted. A duplicate is still replaced by the imported row.
6. Queue an `upsert` outbox record for each accepted or duplicate row in the same transaction.
7. Record accepted, duplicate, and rejected counts in an import receipt after the transaction.

The importer must preserve parent/child relationship validity. It must either import dependency-consistent datasets in dependency order or reject rows that would violate foreign keys; never disable foreign keys or create orphan records.

### 9.4 Structured PDF

The PDF is a human-readable summary only and is not importable. It contains the local generation timestamp and a record-count table for the seven XLSX sections. It must clearly state that XLSX is required for complete round-trip restoration. Do not represent a PDF as a backup archive.

### 9.5 Destructive wipe

Wipe local data requires explicit confirmation outside this PRD’s presentation scope. Delete in child-before-parent order: outbox, conflicts, transactions, business entries, personal entries, expenses, reminders, business accounts, profiles, transfer receipts. Do not wipe secure PIN material unless an explicit separate security-reset action authorizes it.

## 10. Profile section options

The Profile/Settings domain must expose these product options, without prescribing their presentation:

- profile management: create, select active, and safely delete profiles with mandatory transaction reassignment where applicable;
- expense tracking;
- synchronization and backup status, including pending durable operations;
- XLSX import and XLSX/PDF export;
- local financial reports;
- reminder management;
- notification-permission request for reminders;
- app security settings: set/change/clear PIN and use biometrics when supported;
- Google Drive backup/restore capability status;
- Firebase/Google account and synchronization capability status once enabled.

Theme selection and all visual preferences are intentionally excluded from this rebuild specification.

## 11. Local PIN and biometric requirements

PIN must be exactly four ASCII digits. Never store the PIN itself. Generate a fresh cryptographically secure 32-byte salt, derive a 256-bit verifier using PBKDF2-HMAC-SHA-256 with exactly 210,000 iterations, and store only `base64url(salt):base64url(verifier)` in secure device storage. Verify derived bytes with a constant-time comparison.

Persist failed-attempt state in secure storage. Each failed verification increments the count. At five failures, lock PIN verification for 30 seconds. A successful verification resets the count and lock. During a live lock, verification returns failure without deriving/comparing a PIN. Clearing a PIN clears both records.

Biometric availability requires both device support and biometric capability. Biometric authentication must request biometric-only, sticky authentication for a sensitive transaction; platform exceptions or unavailable capability return failure, not an app crash. Biometric authentication does not expose or replace the stored PIN verifier.

Enable platform protections to prevent screen capture while the app is active and redact sensitive content from app-switcher previews where the operating system supports it.

## 12. Local-first synchronization architecture

For every create, update, soft delete, restore, reassignment, or imported record, atomically write the local row plus a versioned outbox record. Use a unique idempotency key containing entity type, entity ID, operation, and mutation timestamp. Pending work is every outbox row with no acknowledgement timestamp.

The local sync state may report offline and list pending operations even before a transport exists. Retrying, acknowledgment, backoff, and transport execution must be idempotent. Financial conflicts must never be silently field-merged. Required resolution options are: keep local, keep cloud, or duplicate as a new record. Record both versions and the selected resolution audit data.

## 13. Firebase, Google Authentication, and Google Drive integration

### 13.1 Required future Firebase behaviour

Firebase Authentication establishes cloud ownership. Google Sign-In must use the approved OAuth client configuration and issue a Firebase-authenticated user identity; it must not use a locally trusted email string as identity. Firestore replicates acknowledged local records; Firebase Storage is limited to approved attachment replication. All Firestore documents must be scoped by authenticated user ID, and Security Rules must deny cross-user access.

The sync transport consumes the durable outbox, sends idempotent upsert/delete operations, acknowledges only after confirmed remote success, and preserves unsent operations after process death. Initial synchronization and remote changes must land in local SQLite before local readers observe them. Conflict handling follows section 12.

### 13.2 Required future Google Drive behaviour

Google Drive is a versioned backup and verified-restore provider, not a live synchronization database. Drive access must use Google OAuth with the least-privilege scope required for app-created backup files. A Drive backup is a versioned XLSX archive (with optional separately managed metadata); restore validates schema and relationships using the same import rules before changing local data. It must provide reconciliation/rollback safeguards and never silently overwrite local data.

### 13.3 Activation gate

Firebase Authentication, Google Sign-In, Firestore/Storage replication, and Google Drive remain unavailable until all of the following exist: separate development/staging/production configuration; OAuth credentials; Firebase Security Rules; emulator rule and integration tests; App Check plan; consent/privacy copy; backup/restore and conflict-resolution tests; operational rollback plan. Until then, capability calls must return an explicit unavailable state without corrupting or blocking local functionality.

## 14. Performance and smoothness requirements

- Never perform database I/O, XLSX/PDF generation, crypto derivation, JSON serialization of large payloads, or file hashing on the frame-critical execution path.
- Use paginated/limited queries for potentially unbounded active-record lists; enforce the listed indexes and add measured indexes for real query plans only.
- Execute parsing and large import/export work off the interactive path; support cancellation before commit where feasible. Keep database import commit atomic.
- Avoid loading complete attachment content into memory for report/list calculations.
- Recompute only invalidated totals; cache only with explicit invalidation tied to local mutation commits.
- Use repository streams/events to refresh affected data, not periodic full-table polling except narrowly scoped sync-status observation.
- Benchmark cold start, save latency, aggregate-report latency, 200-line parsing, a large XLSX archive, and a restore on low/mid-range Android devices before release. Set budgets from measured baselines and fail release verification on regression.

## 15. Definition of done

The rebuild is complete only when every phase document is complete, all mandatory verification evidence exists, all pure-domain tests pass, database migration tests pass, import/export round-trip tests pass, physical-device tests pass, and the cloud activation gate remains enforced until its prerequisites are fulfilled.

## 16. Mandatory per-file three-pass recheck protocol

After writing or materially changing **every code file** in every phase, complete all three passes before starting the next file:

1. **Static pass:** formatter, analyzer/type checker/linter, import/dependency check, and inspection for secrets, floating-point money, direct presentation-to-SQL access, and unintended UI specification.
2. **Behavioural pass:** run or add focused unit tests for the file’s invariants, boundary cases, error paths, null handling, concurrency/transaction expectations, and required data rules.
3. **Integration/regression pass:** run the relevant repository/database/transfer/security integration tests and then inspect the diff against this PRD line by line.

Record the commands, result, and reviewer/agent conclusion for all three passes in the phase verification log. A failed or unavailable pass blocks phase completion. Three checks materially reduce error risk but no honest engineering process can guarantee a specific numerical probability such as 0.001%; release confidence must be based on this recorded evidence and physical-device validation.

## 17. Delivery phases

Implementation order and file-level verification requirements are defined in the companion documents:

- `phase_01_foundation.md`
- `phase_02_accounting.md`
- `phase_03_parser_reports.md`
- `phase_04_transfer_security.md`
- `phase_05_cloud_integration.md`
- `phase_06_validation_release.md`
