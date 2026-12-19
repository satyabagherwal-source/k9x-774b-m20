# Candidate Directive: RoPE Boundary De-Synchronization Under 256K YaRN Scaling (BUG-XING-01)

- **Directive ID**: `CD-REV-B06FA4`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `hf-venastine-research-xing4.0-29b-a4b-gguf`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/hf-venastine-research-xing4.0-29b-a4b-gguf-learnings.md`
- **Observed At**: 2026-12-19T15:55:27.853Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Long context extensions ($>64\text{K}$) with high base factors ($64\times$) require non-uniform spectral scaling (YaRN) where local high frequencies are isolated from interpolation.
```

## Identified Root Cause / Problem
Linear frequency interpolation scales all RoPE dimensions uniformly. High frequencies represent local position relationships; dilating them causes local syntax parsing to collapse. YaRN applies a ramp function between `beta_slow` ($1.0$) and `beta_fast` ($32.0$): low frequencies are fully interpolated by `factor=64`, while high frequencies remain untouched.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
