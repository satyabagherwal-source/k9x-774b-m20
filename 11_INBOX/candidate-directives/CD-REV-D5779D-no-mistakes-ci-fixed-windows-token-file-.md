# Candidate Directive: no-mistakes(ci): Fixed Windows token file test failure in TestWriteTokenFileRepl

- **Directive ID**: `CD-REV-D5779D`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `meshery-meshery`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/meshery-meshery-learnings.md`
- **Observed At**: 2026-11-29T04:43:37.144Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
When implementing operations in `mesheryctl/pkg/utils/token_file_permissions_windows_test.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in meshery/meshery. All inputs crossing module boundaries must be explicitly verified before state persistence.
```

## Identified Root Cause / Problem
Prevents defects observed in production commit `b563294d`: no-mistakes(ci): Fixed Windows token file test failure in TestWriteTokenFileReplacesFileWithOpenReader (formerly TestWriteTokenFileRejectsOpenReader). The test previously asserted that an open reader would block WriteTokenFile from updating the token file on Windows. This contradicted the contract established by atomic replacement with POSIX rename semantics (replace open token files on Windows), where WriteTokenFile successfully replaces the destination file while existing open handles retain uncorrupted access to the old unlinked file. The test now asserts that WriteTokenFile succeeds in replacing the file at destination while the open reader retains access to the original token content. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
