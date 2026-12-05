# Candidate Directive: YaRN RoPE Attention Head Frequency Inversion at 256K (BUG-XING-02)

- **Directive ID**: `CD-REV-63BA5B`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `hf-xingchen-agi-xing4.0-29b-a4b`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/hf-xingchen-agi-xing4.0-29b-a4b-learnings.md`
- **Observed At**: 2026-12-05T08:59:10.796Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Continuous RoPE frequency adjustments must enforce floating-point division and monotonic clamping on boundary boundaries.
```

## Identified Root Cause / Problem
Head dimension index bounds were computed with integer truncation rather than float ratios, triggering out-of-order clamping when dimensions were evaluated in descending order of frequency.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
