# Candidate Directive: Hybrid Architecture Linear Attention Precision Underflow (BUG-QWEN38-01)

- **Directive ID**: `CD-REV-255846`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `hf-unsloth-qwen3.8-27b-gguf`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/hf-unsloth-qwen3.8-27b-gguf-learnings.md`
- **Observed At**: 2026-12-10T05:40:05.582Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Recurrent and convolution weights in hybrid language models cannot be treated as standard Transformer feed-forward matrices; they behave as dynamic filters and require at least 8-bit or 32-bit float stabilization.
```

## Identified Root Cause / Problem
The 1D convolution depthwise filter expects high-dynamic-range weights to stabilize the hidden state. In symmetric 4-bit formats, the scale factor $\Delta$ is shared across groups of 32 or 256 weights. Because convolution weights for SSM state spaces have localized, sharp delta distributions, coarse block scaling destroys zero-centering, causing numerical saturation.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
