# Candidate Directive: Project Learning Record (Full-Spectrum Forensic Harvest): HauhauCS/Qwen3.8-27B-Uncensored-HauhauCS-Aggressive-MTP-GGUF

- **Directive ID**: `CD-REV-AE2791`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain M (Feedback & Evolution Intelligence)
- **Source Repository**: `hf-hauhaucs-qwen3.8-27b-uncensored-hauhaucs-aggressive-mtp-gguf`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/hf-hauhaucs-qwen3.8-27b-uncensored-hauhaucs-aggressive-mtp-gguf-learnings.md`
- **Observed At**: 2026-12-17T10:09:41.124Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain M, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
- **Primary Text Backbone:** Decoupled 27B parameter transformer weights quantized via custom Pareto importance matrices (`_K_P` quant profiles), preventing high-magnitude outlier weights in critical down-projection and gate-projection layers from saturating lower-bit mantissas.
- **NextN Head Preservation:** Auxiliary heads (`model.layers.N.mtp_head` or equivalent next-token prediction blocks) are maintained in high precision (e.g., Q8_0 or original scale) to preserve speculative token proposal logits without entropy collapse.
- **Multimodal Projector Decoupling:** The spatial cross-attention/projector weights are segregated into a standalone BF16 GGUF file. Mixing vision projection matrices into low-bit text GGUF quantizers causes irrecoverable spatial token hallucination.

---
```

## Identified Root Cause / Problem
> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/hf-hauhaucs-qwen3.8-27b-uncensored-hauhaucs-aggressive-mtp-gguf-learnings.md`  
> **Source**: huggingface ([https://huggingface.co/HauhauCS/Qwen3.8-27B-Uncensored-HauhauCS-Aggressive-MTP-GGUF](https://huggingface.co/HauhauCS/Qwen3.8-27B-Uncenso

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain M governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
