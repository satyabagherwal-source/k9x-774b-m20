# Candidate Directive: Forensic Learning Record (Deep Inspection): sqldelight/sqldelight

- **Directive ID**: `CD-REV-F81644`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain A (Human & Need Intelligence)
- **Source Repository**: `sqldelight-sqldelight`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/sqldelight-sqldelight-learnings.md`
- **Observed At**: 2026-12-24T18:16:25.580Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain A, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
- **Issue #6383** (2026-11-12): **False positive: "Join condition always evaluates to true"**
  *Symptoms*: ### SQLDelight Version  2.3.2  ### IDE Version  Android Studio Rabbit 1 | 2026.2.1  ### Dialect  SQLite  ### Describe the Bug  Not a crash or a functional issue, but a false positive underline warning in the IDE.  Basic reproducer below, where the `t2.id = t1.id` checks are both underlined with the "Join condition always evaluates to true" warning:  ```sql CREATE TABLE MyTable (   id TEXT PRIMARY KEY,   name TEXT );  CREATE VIEW MyView AS SELECT t.id, t.name FROM MyTable t;  selfJoin: SELECT t1.name, t2.name FROM MyTable t1 JOIN MyTable t2 ON t2.id = t1.id;  viewToOwnTable: SELECT v.name, t.name FROM MyView v JOIN MyTable t ON t.id = v.id; ```  which gives:  <img width="541" height="374" alt="Image" src="https://github.com/user-attachments/assets/e63981d7-0599-4e7c-984f-923d4b2bf563" />  ### Stacktrace  ```shell None ```
```

## Identified Root Cause / Problem
- **Issue #6383** (2026-11-12): **False positive: "Join condition always evaluates to true"**
  *Symptoms*: ### SQLDelight Version  2.3.2  ### IDE Version  Android Studio Rabbit 1 | 2026.2.1  ### Dialect  SQLite  ### Describe the Bug  Not a crash or a functional issue, but a false positive underline warning in the IDE.  Basic reproducer below, where the `t2.id = t1.id` checks are both underlined with the "Join condition always evaluates to true" warning:  ```sql CREATE TABLE MyTable (   id TEXT PRIMARY KEY,   name TEXT );  CREATE VIEW MyView AS SELECT t.id, t.name FROM MyTable t;  selfJoin: SELECT t1.name, t2.name FROM MyTable t1 JOIN MyTable t2 ON t2.id = t1.id;  viewToOwnTable: SELECT v.name, t.name FROM MyView v JOIN MyTable t ON t.id = v.id; ```  which gives:  <img width="541" height="374" alt="Image" src="https://github.com/user-attachments/assets/e63981d7-0599-4e7c-984f-923d4b2bf563" />  ### Stacktrace  ```shell None ```

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain A governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
