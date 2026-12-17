# Candidate Directive: Cross-Architecture Dimension Mismatch on Video-to-Image Adapter Porting

- **Directive ID**: `CD-REV-20B08A`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `hf-akhaliq-minimax-h3-image-character-swap`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/hf-akhaliq-minimax-h3-image-character-swap-learnings.md`
- **Observed At**: 2026-12-17T15:10:15.645Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Adapters derived from multidimensional architectures (e.g., Video DiTs) can be ported to sub-dimensional base models (e.g., Image DiTs) by filtering out orthologous manifolds (temporal layers) and statically fusing identical spatial manifolds, avoiding runtime dependency crashes.
```

## Identified Root Cause / Problem
Architectural divergence between video DiT backbones (which interleave spatial and temporal attention blocks) and image DiT backbones (which solely use spatial blocks). Naive runtime LoRA injectors reject the entire checkpoint when parameter keys fail to align.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
