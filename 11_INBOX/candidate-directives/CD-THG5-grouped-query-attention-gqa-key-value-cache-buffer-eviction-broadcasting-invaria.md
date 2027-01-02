# Candidate Directive: [CD-THG5] Grouped Query Attention (GQA) Key-Value Cache Buffer Eviction & Broadcasting Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-naklecha-caramel-2-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-02T09:52:28.348Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-naklecha-caramel-2-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-naklecha-caramel-2-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-02T09:52:28.348Z`  
> **Learning ID**: `LEARN-EVO-hf-naklecha-caramel-2-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When serving asymmetric Multi-Head / Grouped Query Attention models (e.g., $16$ Query Heads to $2$ Key-Value Heads, $N_{rep} = 8$), the runtime inference engine MUST store Key and Value tensors in their native compressed head count ($N_{kv}$) in the static/dynamic KV cache, and ONLY expand/repeat them to $N_q$ heads inside the inner flash-attention kernel or immediately prior to batch matrix multiplication. Furthermore, KV cache concatenation MUST enforce pre-allocated boundary limits to prevent re-allocation thrashing on unified memory architectures.

**WHY**:
Expanding $N_{kv}=2$ to $N_q=16$ prior to storing in the KV cache inflates memory consumption by $800\%$ ($8\times$), exhausting unified RAM on edge devices (such as 8GB/16GB MacBooks) and destroying L2 cache locality during autoregressive generation loops.

**WHEN TO APPLY**:
All autoregressive language and speech transformer backbones operating with $N_q \neq N_{kv}$ (Grouped Query Attention or Multi-Query Attention) deployed on memory-constrained unified devices.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import mlx.core as mx
import mlx.nn as nn

class GQAKVCache:
    def __init__(self, num_kv_heads: int, head_dim: int, max_length: int = 8192):
        self.num_kv_heads = num_kv_heads
        self.head_dim = head_dim
        self.max_length = max_length
        self.current_len = 0
        self.k_cache = None
        self.v_cache = None

    def update(self, k: mx.array, v: mx.array) -> tuple[mx.array, mx.array]:
        """
        k, v shapes: [batch_size, seq_len, num_kv_heads, head_dim]
        Store strictly as num_kv_heads. Never repeat before caching!
        """
        batch_size, seq_len, n_kv, h_dim = k.shape
        assert n_kv == self.num_kv_heads, f"Expected {self.num_kv_heads} heads, got {n_kv}"
        
        if self.current_len + seq_len > self.max_length:
            raise BufferError(f"KV Cache overflow: {self.current_len + seq_len} > {self.max_length}")

        if self.k_cache is None:
            self.k_cache = k
            self.v_cache = v
        else:
            self.k_cache = mx.concatenate([self.k_cache, k], axis=1)
            self.v_cache = mx.concatenate([self.v_cache, v], axis=1)
            
        self.current_len += seq_len
        return self.k_cache, self.v_cache

def repeat_kv_for_attention(x: mx.array, n_rep: int) -> mx.array:
    """
    Broadcasts [B, S, N_kv, D] -> [B, S, N_q, D] via zero-copy expansion.
    """
    if n_rep == 1:

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-02T09:52:28.564Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798883548564",
    "title": "Grouped Query Attention (GQA) Key-Value Cache Buffer Eviction & Broadcasting Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-naklecha-caramel-2-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "208eba7802393284fa52a1ad4d8207c1e0e6e43b1b545f7a9af234f44d818056"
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
        "Harvested/verified timestamp recorded: 2027-01-02T09:52:28.564Z"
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
  "auth_token": "09f4a59b051f06a9536d21062a7e2efe0c63bf48c30b14397d8a2c43b4c4bc80"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
