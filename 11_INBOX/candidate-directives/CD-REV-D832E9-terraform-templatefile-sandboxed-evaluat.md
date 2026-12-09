# Candidate Directive: Terraform `templatefile` Sandboxed Evaluation & Traversal Boundary (BUG-IAC-TPL-01)

- **Directive ID**: `CD-REV-D832E9`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `aquasecurity-trivy`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/aquasecurity-trivy-learnings.md`
- **Observed At**: 2026-12-09T08:17:37.035Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Template engines within static scanners must receive a delayed-evaluation closure (`func() map[string]function.Function`) containing self-referencing sandbox functions, while keeping file I/O operations scoped to the virtual target filesystem.
```

## Identified Root Cause / Problem
The Terraform file detection logic only allowed `.tf`, `.tf.json`, `.tfvars`, `.tofu`, `.tofu.json`. The function table was constructed statically without a recursive closure passing the global function scope back into `MakeTemplateFileFunc`.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
