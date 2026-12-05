# Candidate Directive: [CD-MXCV] Dual-EOS Stopping Criterion Invariant in Speculative Generation

<!-- PROVENANCE_START
{
  "source_repository": "hf-apple-lensvlm-9b-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T09:28:35.751Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-apple-lensvlm-9b-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-apple-lensvlm-9b-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T09:28:35.751Z`  
> **Learning ID**: `LEARN-EVO-hf-apple-lensvlm-9b-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When an inference pipeline leverages Multi-Token Prediction (MTP) or speculative decoding alongside multiple valid end-of-sequence tokens (e.g., `<|im_end|>` and `<|endoftext|>`), the termination checker MUST evaluate candidate tokens as an atomic membership set over all speculative candidate indices, and MUST NOT truncate output buffers without rolling back KV/SSM states for non-committed tokens.

**WHY**:
In `LensVLM-9B`, `generation_config.json` specifies `eos_token_id: [248046, 248044]`, where `248046` is `<|im_end|>` (chat turn termination) and `248044` is `<|endoftext|>` / `pad_token_id`. If speculative prediction emits an EOS token at token slot $i+1$ while predicting an invalid token at slot $i+2$, a naive scalar equality check (`token == eos_id`) fails on arrays, or checking only slot $i+2$ allows the model to hallucinate past the real stop sequence, leaking uninitialized KV slots.

**WHEN TO APPLY**:
All autoregressive loops utilizing multiple EOS tokens (`list[int]`), batched sequence completion, or multi-token lookahead verification.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
def check_speculative_eos_and_rollback(
    predicted_tokens: torch.Tensor, # [Batch, MTP_Steps]
    eos_token_ids: set[int],
    current_cache_length: int
) -> tuple[torch.Tensor, int, bool]:
    """
    Safely handles dual EOS detection across speculative token bursts.
    Returns: (committed_tokens, valid_length, has_stopped)
    """
    batch_size, mtp_steps = predicted_tokens.shape
    assert batch_size == 1, "Streaming speculative decoding optimized for unit batch"
    
    tokens = predicted_tokens[0].tolist()
    first_eos_idx = -1
    
    for idx, t in enumerate(tokens):
        if t in eos_token_ids:
            first_eos_idx = idx
            break
            
    if first_eos_idx != -1:
        # Commit tokens up to and including the EOS token
        committed = predicted_tokens[:, :first_eos_idx + 1]
        valid_length = current_cache_length + first_eos_idx + 1
        return committed, valid_length, True
        
    return predicted_tokens, current_cache_length + mtp_steps, False
```

**NEGATIVE CONSTRAINT**:
```python
# NEVER use scalar comparison or ignore earlier speculative tokens
def bad_check_eos(tokens, eos_token_id):
    # Fails if eos_token_id is a list [248046, 248044] (raises TypeError or evaluates truthiness incorrectly)
    # Also ignores if tokens[0] is EOS but tokens[1] is non-EOS!
    if tokens[:, -1] == eos_token_id:
        return True
    return False

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T09:28:35.935Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796462915935",
    "title": "Dual-EOS Stopping Criterion Invariant in Speculative Generation",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-apple-lensvlm-9b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "f264194fd52adb34428309dc3935d24b347bd3422cfce072011a5feaeaa5a51d"
  },
  "evidence_fingerprint": "NO_EVIDENCE",
  "dimensions": {
    "source_reliability": {
      "status": "FAIL",
      "score": 0,
      "tier": "UNTRUSTED_EXTERNAL",
      "findings": [
        "MISSING_SOURCE_URI: Knowledge has no source URL or locator"
      ],
      "details": [
        "Source is completely untraceable; origin cannot be verified."
      ]
    },
    "evidence_quality": {
      "status": "WARN",
      "score": 0.2,
      "corroboration_tier": "INDEPENDENCE_UNVERIFIED",
      "effective_sources": 0,
      "direct_evidence_ratio": 0,
      "findings": [
        "NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records"
      ],
      "details": [
        "Claim is uncorroborated; relies solely on raw unverified source text."
      ]
    },
    "technical_correctness": {
      "status": "PASS",
      "score": 1,
      "is_adversarial": false,
      "has_dangerous_security": false,
      "directive_opposition": false,
      "opposing_rule": null,
      "unsupported_assumptions": [],
      "findings": [],
      "details": [
        "No direct opposition with canonical operating directives",
        "Substantive technical content verified (> 40 chars)"
      ]
    },
    "reusability": {
      "status": "PASS",
      "score": 1,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
        "Expresses generalized engineering invariants (3 architectural markers)",
        "Explicit WHEN TO APPLY scope defined"
      ]
    },
    "completeness": {
      "status": "PASS",
      "score": 1,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)",
        "Includes explicit negative example / anti-pattern contrast"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-05T09:28:35.935Z"
      ]
    },
    "duplication_and_conflict": {
      "status": "PASS",
      "score": 1,
      "is_duplicate": false,
      "duplicate_target": null,
      "is_contradiction": false,
      "conflicting_rule": null,
      "findings": [],
      "details": []
    }
  },
  "detected_contradictions": [],
  "missing_information": [
    "Source provenance",
    "Empirical evidence records"
  ],
  "limitations": [
    "Staleness risk: MEDIUM"
  ],
  "evidence_references": [],
  "auth_token": "d28f3f1dc88df3136140f479c02b66e1fa56b2113d145febe88fb8be88f5875b"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
