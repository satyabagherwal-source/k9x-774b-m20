# Candidate Directive: Context Window Truncation on GGUF Metadata Header (BUG-MUSE-02)

- **Directive ID**: `CD-REV-EFF381`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `hf-unsloth-muse-glimmer-1.5-30b-gguf`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/hf-unsloth-muse-glimmer-1.5-30b-gguf-learnings.md`
- **Observed At**: 2027-01-02T10:13:14.439Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Configuration extraction parsers must never apply arbitrary legacy clamping caps to model hyper-parameters. Always prioritize explicit architecture declarations over framework defaults.
```

## Identified Root Cause / Problem
The conversion script used a hardcoded fallback: `context_length = min(config.max_position_embeddings, 131072)`.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
