# Candidate Directive: Grok Build Limit Misclassification and Session Directory Over-Harvesting (BUG-ST-02)

- **Directive ID**: `CD-REV-DB3002`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain A (Human & Need Intelligence)
- **Source Repository**: `erkamyaman-sleepytoken`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/erkamyaman-sleepytoken-learnings.md`
- **Observed At**: 2026-12-31T08:51:11.672Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain A, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Agent session logs rarely adhere to OpenAI schema standards. Mining engines must validate schemas structurally: restrict search directories tightly (e.g., `~/.grok/sessions`), filter command executions (`is_bash: false`), and de-duplicate adjacent inputs.
```

## Identified Root Cause / Problem
Unconstrained session file pattern (`~/.grok` recursively for all `.json` and `.jsonl`) combined with missing limit patterns specific to xAI's `grok-build` CLI output. Furthermore, Grok Build's `prompt_history.jsonl` interleaved bash command executions without explicit role fields (`user`/`assistant`).

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain A governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
