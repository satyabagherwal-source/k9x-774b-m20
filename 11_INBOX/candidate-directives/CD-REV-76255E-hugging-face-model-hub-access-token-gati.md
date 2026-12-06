# Candidate Directive: Hugging Face Model Hub Access Token Gating Deserialization Failure (BUG-PYAN-01)

- **Directive ID**: `CD-REV-76255E`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `hf-pyannote-speaker-diarization-community-1`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/hf-pyannote-speaker-diarization-community-1-learnings.md`
- **Observed At**: 2026-12-06T08:43:49.151Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
In modular distributed model pipelines where configuration files define secondary repository endpoints, authentication state must be treated as a scoped context and injected into all dependent child deserializers.
```

## Identified Root Cause / Problem
The `from_pretrained` class method downloaded and parsed `config.yaml`, creating sub-components via dynamic introspection (`get_class_by_name`). It failed to forward kwargs (`use_auth_token` / `token`) to the child `Model.from_pretrained()` constructors.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
