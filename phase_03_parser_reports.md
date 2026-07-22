# Phase 03 — Offline Parsing and Reports

## Goal

Implement deterministic pasted-message parsing and local report aggregation without cloud dependence.

## Build instructions

1. Implement parser normalization, 32,000-character / 200-line limits, blank-line block formation, and source-line tracking exactly as PRD section 7.1.
2. Implement all recognizers in the stated precedence/order: direction, method, phone, bank name, amount, date, time.
3. Implement candidate warnings, confidence score, fallback local date, party fallback, and `canSave` predicate exactly as specified.
4. Do not persist candidates in the parser. A separate transaction-saving service may save only a reviewed, valid candidate.
5. Implement a report repository that validates date bounds and aggregates Personal, Business, and only the active profile’s Transactions. Explicitly exclude Expenses from the unified report.
6. Add query-plan checks/index coverage for report date ranges and profile transaction ordering.

## Acceptance criteria

- Bengali digits, CRLF, nonbreaking spaces, hyphen variants, missing fields, invalid dates, ambiguous direction, and unlabelled numbers are covered by deterministic tests.
- The parser chooses the last contextual/trailing currency amount and the first valid phone/date/time as stated in the PRD.
- A confidence score never bypasses invalid `canSave` criteria.
- Reports produce zero sections when no active profile exists and reject reversed date ranges.

## Per-code-file recheck

Run all three PRD section 16 passes after every code file. For parser files, the behavioural pass must include a regression corpus of real-format but non-sensitive synthetic messages; for report files, it must include SQL aggregation fixtures and date-boundary tests.
