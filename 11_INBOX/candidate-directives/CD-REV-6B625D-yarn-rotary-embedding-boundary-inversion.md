# Candidate Directive: YaRN Rotary Embedding Boundary Inversion at 512k Context (BUG-LONGCAT-01)

- **Directive ID**: `CD-REV-6B625D`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `hf-meituan-longcat-longcat-2.5`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/hf-meituan-longcat-longcat-2.5-learnings.md`
- **Observed At**: 2026-12-31T12:26:40.208Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Frequency blending ramps in high-ratio YaRN scaling (factor $\ge 32$) must be clamped strictly to $[0.0, 1.0]$ in fp32 before computing sinusoidal phase tables.
```

## Identified Root Cause / Problem
The calculation of the wavelength $\lambda = \frac{2\pi}{\theta^{2i/d}}$ did not clamp the blend ratio between the YaRN interpolated frequencies and the original frequencies to $[0.0, 1.0]$. At factor 120, $(dim / 2)$ ratios caused float32 overflow in positional indexing.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
