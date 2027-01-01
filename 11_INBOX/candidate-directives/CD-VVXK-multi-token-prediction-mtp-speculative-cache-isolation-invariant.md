# Candidate Directive: [CD-VVXK] Multi-Token Prediction (MTP) Speculative Cache Isolation Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-sliderforthewin-looped-qwen3.8-27b-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-01T10:06:39.995Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-sliderforthewin-looped-qwen3.8-27b-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-sliderforthewin-looped-qwen3.8-27b-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-01T10:06:39.995Z`  
> **Learning ID**: `LEARN-EVO-hf-sliderforthewin-looped-qwen3.8-27b-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When running speculative decoding via a secondary MTP prediction head over recurrent latent states, draft verification MUST isolate the Key-Value (KV) cache indices of speculative tokens. Unconfirmed speculative tokens MUST NEVER commit their KV states into the primary sequence cache until formal verification logits pass acceptance thresholds.

**WHY**:
Speculative drafting predicts $K$ tokens ahead ($k \in [1..M]$). If draft tokens update the primary autoregressive KV-cache in-place prior to acceptance verification, a rejection at token $k=2$ corrupts the causal attention context for subsequent tokens, causing irrecoverable context poisoning and garbage output sequences.

**WHEN TO APPLY**:
All speculative decoding systems, MTP architectures (e.g., Qwen3.8 MTP, DeepSeek MTP), and draft-head acceleration plugins in vLLM, TensorRT-LLM, and Apple Silicon MLX engines.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import List, Tuple
import torch

class SpeculativeKVGuard:
    """
    Guarantees speculative token isolation and atomic KV-cache rollback on rejection.
    """
    def __init__(self, primary_kv_cache):
        self.primary_kv_cache = primary_kv_cache
        self.rollback_length = 0

    def stage_speculative_tokens(self, current_seq_len: int, num_speculative_tokens: int) -> None:
        self.rollback_length = current_seq_len
        # Speculative slots are marked volatile; write pointers do not advance base sequence length

    def verify_and_commit(
        self, 
        accepted_mask: List[bool], 
        engine_kv_state: dict
    ) -> int:
        """
        Commits accepted tokens atomically and truncates rejected speculative KV slots.
        Returns accepted token count.
        """
        accepted_count = 0
        for accepted in accepted_mask:
            if not accepted:
                break
            accepted_count += 1
            
        final_valid_seq_len = self.rollback_length + accepted_count
        
        # Enforce hard truncation of speculative residual cache entries
        for layer_idx in range(len(engine_kv_state["keys"])):
            engine_kv_state["keys"][layer_idx] = engine_kv_state["keys"][layer_idx][:, :, :final_valid_seq_len, :]
            engine_kv_state["values"][layer_idx] = engine_kv_state["values"][layer_idx][:, :, :final_valid_seq_len, :]
            
        return accepted_count

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-01T10:06:40.232Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798798000232",
    "title": "Multi-Token Prediction (MTP) Speculative Cache Isolation Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-sliderforthewin-looped-qwen3.8-27b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "25a12864b9e4a7f3ef0603b7a76b4e35be97acc9432f29f22da7cd94ff4ddd48"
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
      "score": 0.85,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2027-01-01T10:06:40.232Z"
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
  "auth_token": "553e3ae179b235678707c6482f4ad3f6fcd891733ef3da6f53c9296df281f5ae"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
