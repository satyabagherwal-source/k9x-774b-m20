# Candidate Directive: Add attention weight, boost, named and drawn curves, sharpness and taper to cond

- **Directive ID**: `CD-REV-B35534`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `wasasquatch-was-node-suite-comfyui`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/wasasquatch-was-node-suite-comfyui-learnings.md`
- **Observed At**: 2026-12-24T21:20:39.411Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
When implementing operations in `FEATURES.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in WASasquatch/was-node-suite-comfyui. All inputs crossing module boundaries must be explicitly verified before state persistence.
```

## Identified Root Cause / Problem
Prevents defects observed in production commit `5ed350d7`: Add attention weight, boost, named and drawn curves, sharpness and taper to conditioning stems; Add model and keys inputs and a model output to Conditioning Stem Builder and MiniMax H3 Prompt; Add emphasis editor with presets, sliders and curve drawing to the Conditioning Stem Builder window; Add also to MiniMax H3 Asset, one node playing its picture, clip or sound in several places; Add Stems view to the Prompt Timeline's scene, header and footer prompts; Add Assets view to the Prompt Timeline's media bin, placing attached assets again on their own node; Patch MiniMax H3 Conditioning refusing saved blocks with reference files and missing changed stems; Patch beat map images and workflows marked executable; Documentation updates. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
