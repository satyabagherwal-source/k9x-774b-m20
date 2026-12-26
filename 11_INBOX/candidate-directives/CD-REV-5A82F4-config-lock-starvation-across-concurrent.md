# Candidate Directive: Config Lock Starvation Across Concurrent Agents (BUG-WT-02)

- **Directive ID**: `CD-REV-5A82F4`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `max-sixty-worktrunk`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/max-sixty-worktrunk-learnings.md`
- **Observed At**: 2026-12-26T11:10:03.523Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Concurrency controls must be pushed down to the absolute lowest architectural boundary (`Repository::write_config`) rather than patched ad-hoc at high-level command call sites.
```

## Identified Root Cause / Problem
Low-level `set_config` used direct process invocation without polling. While Git 2.56 supports `core.configLockTimeout`, older Git binaries immediately exit with status code 255/`-1`. The initial workaround in `plugins.rs` handled only marker writes, leaving state variable writes exposed.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
