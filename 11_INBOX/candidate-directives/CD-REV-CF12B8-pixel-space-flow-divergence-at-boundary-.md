# Candidate Directive: Pixel-Space Flow Divergence at Boundary $t \to 0$ (BUG-IRIS-01)

- **Directive ID**: `CD-REV-CF12B8`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `hf-speridlabs-iris-3b`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/hf-speridlabs-iris-3b-learnings.md`
- **Observed At**: 2026-12-14T10:47:45.991Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
High-dimensional pixel-space flow vectors require time-dependent CFG scaling ($s(t) \to 0$ as $t \to 0$) to avoid velocity variance explosion when transitioning off standard Gaussian noise.
```

## Identified Root Cause / Problem
Unlike latent spaces where variance is bounded by learned autoencoder latent spheres, raw RGB noise scaled across $1024 \times 1024 \times 3$ has dimension $D = 3,145,728$. The Euclidean norm of noise is $\|x\|_2 \approx \sqrt{D} \approx 1773$. Initial velocity steps under extreme CFG destabilize 16-bit half precision operations.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
