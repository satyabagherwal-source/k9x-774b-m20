# Candidate Directive: KV-Cache and Recurrent State Divergence Across Dynamic Loops (BUG-DORY-01)

- **Directive ID**: `CD-REV-68723F`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `hf-nvidia-nvidia-nemotron-labs-dory2.0-4b-gguf`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/hf-nvidia-nvidia-nemotron-labs-dory2.0-4b-gguf-learnings.md`
- **Observed At**: 2026-12-24T10:14:26.711Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
In recurrent looped networks, layer execution index and sequence position index are orthogonal dimensions; temporal encodings (RoPE) must be indexed purely by sequence step $t$.
```

## Identified Root Cause / Problem
The attention backend incremented positional tracking variables inside the layer execution loop instead of scoping positional indexing strictly to the token time-step $t$, failing to account for intra-token recurrence passes.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
