# Candidate Directive: Scale Inversion Crash in MoE Layer Splicing (BUG-TRANSPLANT-01)

- **Directive ID**: `CD-REV-1A0156`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `hf-sc117-qwen3.8-flash-next-gsq-rco-abliterated-gguf`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/hf-sc117-qwen3.8-flash-next-gsq-rco-abliterated-gguf-learnings.md`
- **Observed At**: 2026-12-12T12:36:17.690Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
High-sensitivity routing layers (MoE routers, RoPE theta scales, normalization multipliers) must never be subjected to cross-donor quantization transplant unless the full calibration state is recomputed.
```

## Identified Root Cause / Problem
GSQ calibrates optimal second-order scales using full dataset Hessian traces. Re-quantizing MoE routers in isolation changes softmax logit scales ($x W_{\text{gate}}^T$), destroying top-$k$ expert selection dynamics.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
