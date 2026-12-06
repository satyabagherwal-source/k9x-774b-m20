# Candidate Directive: Embedded Chat Template Reasoning Token Explosion (BUG-MCPMV-01)

- **Directive ID**: `CD-REV-12338E`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `hf-openbmb-minicpm-v-4.7-35b-a3b-gguf`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/hf-openbmb-minicpm-v-4.7-35b-a3b-gguf-learnings.md`
- **Observed At**: 2026-12-06T10:00:09.529Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
If an inference engine automatically passes variables into template contexts, do not rely on conditional Jinja branches for default behaviors. Hard-code the suppressed state in the default distribution and deliver alternate behavior via isolated file trees.
```

## Identified Root Cause / Problem
`llama.cpp`'s template renderer automatically sets the Jinja environment variable `enable_thinking = true` unless specifically guarded. If the Jinja template has:
  `{% if enable_thinking is not defined or enable_thinking %}[Start thinking]...`
  the client CLI flag `--reasoning off` fails to suppress thinking when Jinja defaults fail open.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
