# Phase 02 — Accounting Domains and Local Repositories

## Goal

Implement Personal, Business, Profiles, Transactions, Expenses, and Reminders with exact validation, soft deletion, atomic outbox behaviour, and calculation rules.

## Build instructions

1. Implement Personal entity, validator, mapper, repository, active/deleted querying, search normalization, soft delete/restore, and safe 30-day purge only when no unacknowledged outbox operation exists for that record.
2. Implement Business accounts/entries, one-active-cash-account constraint, active account enforcement, account cascade delete/restore, and exact business totals/profit equation.
3. Implement Profiles, active-profile metadata, first-profile activation, prevention of deleting the last active profile, and mandatory active-transaction reassignment before profile deletion.
4. Implement profile transactions with active-profile validation, positive amount validation, and mandatory number for `gave` direction.
5. Implement Expenses and monthly half-open interval total.
6. Implement Reminders, enable/fired state transitions, scope/repeat storage, and the exact schedule algorithm.
7. Ensure every mutation described above writes its outbox operation inside the same SQLite transaction.

## Acceptance criteria

- Deleted records are excluded from every active list and calculation.
- Personal, business, transaction, and expense totals match PRD section 6 exactly at zero, boundary, and large-value cases.
- Business deletion never leaves active linked entries; profile deletion never leaves active transactions linked to a deleted profile.
- Reminder month-end scheduling test covers 28/29/30/31-day transitions.
- Each domain repository has failure-path, rollback, and soft-delete tests.

## Per-code-file recheck

Use all three PRD section 16 passes after every code file. Include SQL transaction rollback tests for repositories and boundary tests for validators/calculators before marking a file complete.
