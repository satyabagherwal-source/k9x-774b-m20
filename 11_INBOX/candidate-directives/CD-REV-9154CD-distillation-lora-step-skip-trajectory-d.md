# Candidate Directive: Distillation LoRA Step-Skip Trajectory Divergence (BUG-ZIT-02)

- **Directive ID**: `CD-REV-9154CD`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `hf-comfy-org-z-image-turbo`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/hf-comfy-org-z-image-turbo-learnings.md`
- **Observed At**: 2026-12-30T08:46:23.415Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Distillation patch adapters modify the differential equation solver constraints; runtime schedulers must guard and bind maximum step parameters to the loaded distillation state.
```

## Identified Root Cause / Problem
The base model uses standard continuous-time flow matching or DDPM scheduling, which requires fine-grained gradient steps ($\ge 20$). The Turbo patch is trained via adversarial distillation or distribution matching distillation (DMD), warping the vector field into single-step jumps. Applying standard multi-step scheduling causes recursive over-sharpening.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
