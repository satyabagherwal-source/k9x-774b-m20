# Candidate Directive: 2-Bit Coordinate Sign Inversion in Bounding Box Decoding (BUG-MIRAGE-01)

- **Directive ID**: `CD-REV-5CECBC`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `hf-cactus-compute-mirage`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/hf-cactus-compute-mirage-learnings.md`
- **Observed At**: 2026-12-31T10:00:54.033Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Sub-byte ternary encodings must map the zero-magnitude state to an absolute floating point zero; implicit arithmetic shifts (`code - 1`) corrupt inactive weights into negative activation biases.
```

## Identified Root Cause / Problem
The unquantized model used signed floating-point offsets. When converted to `.cact` 2-bit weights, zero-centering logic subtracted an offset from zero weights, turning neutral activations into negative spatial offsets.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
