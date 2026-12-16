# Candidate Directive: Asymmetric Context Desynchronization via Centered Spectrograms (BUG-OMNI-01)

- **Directive ID**: `CD-REV-B0074B`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `hf-fishaudio-realtime1-mini-thinker`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/hf-fishaudio-realtime1-mini-thinker-learnings.md`
- **Observed At**: 2026-12-16T09:51:06.509Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Audio frontends intended for continuous causal streaming must strictly set `center=False` and preserve residual un-windowed PCM samples in an overlap buffer across chunk boundaries.
```

## Identified Root Cause / Problem
The default PyTorch STFT uses `center=True`, which symmetrically zero-pads waveforms by `n_fft // 2`. When continuous audio was sliced into 1-second buffers, the right-side pad of block $K$ and the left-side pad of block $K+1$ caused phase corruption and injected artificial spectral transients at the boundary.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
