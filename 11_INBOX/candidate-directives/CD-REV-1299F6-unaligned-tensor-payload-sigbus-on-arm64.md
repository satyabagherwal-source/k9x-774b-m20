# Candidate Directive: Unaligned Tensor Payload SIGBUS on ARM64 / Apple Silicon (BUG-GGUF-01)

- **Directive ID**: `CD-REV-1299F6`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `hf-orcarouter-qwen4-35b-a3b-abliterated-gguf`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/hf-orcarouter-qwen4-35b-a3b-abliterated-gguf-learnings.md`
- **Observed At**: 2026-12-09T09:56:42.897Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Memory-mapped binary formats must never assume byte compactness; SIMD boundary alignment is a strict binary contract.
```

## Identified Root Cause / Problem
The metadata section ended on an odd byte offset (`0x42A3`). The writer immediately wrote the tensor descriptor and raw block bytes without inserting null byte padding to satisfy the 32-byte alignment boundary. ARM NEON instructions (`ld1.32`) strictly enforce alignment for vector loads.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
