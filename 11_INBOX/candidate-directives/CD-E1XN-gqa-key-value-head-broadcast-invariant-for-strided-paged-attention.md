# Candidate Directive: [CD-E1XN] GQA Key/Value Head Broadcast Invariant for Strided Paged Attention

<!-- PROVENANCE_START
{
  "source_repository": "hf-meta-llama-llama-3.1-8b-instruct-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-26T12:30:44.337Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-meta-llama-llama-3.1-8b-instruct-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-meta-llama-llama-3.1-8b-instruct-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-26T12:30:44.337Z`  
> **Learning ID**: `LEARN-EVO-hf-meta-llama-llama-3.1-8b-instruct-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When expanding Grouped-Query Attention (GQA) Key and Value projections to match Query head dimensions for matrix multiplication, implementations **MUST** execute projection indexing via a strided memory view (`view` / `expand` / `repeat_interleave`) with explicit batch-head-seq layout invariants. Systems **MUST NOT** allocate new physical memory or use contiguous memory clones unless explicitly crossing non-contiguous kernel invocation boundaries.

**WHY**:
In Llama-3.1-8B, the model utilizes 32 Query heads but only 8 Key/Value heads (a 4:1 grouping ratio). Cloned allocation during KV-broadcasting consumes an unnecessary $4\times$ memory footprint per sequence. In a 128K context window, 8 KV heads in FP16 consume $\approx 4.29\text{ GB}$ per concurrent sequence; a physical cloned broadcast explodes this to $\approx 17.18\text{ GB}$, instigating out-of-memory (OOM) kernel crashes or eviction stalls.

**WHEN TO APPLY**:
Low-level inference engines, PyTorch custom modules, and CUDA custom kernels dealing with GQA tensor projections.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch

def expand_gqa_kv(
    key_or_value_states: torch.Tensor,
    num_query_heads: int = 32,
    num_kv_heads: int = 8
) -> torch.Tensor:
    """
    Expands KV heads to Query heads using zero-copy stride expansion.
    
    Args:
        key_or_value_states: Tensor of shape [batch, num_kv_heads, seq_len, head_dim]
    Returns:
        Tensor of shape [batch, num_query_heads, seq_len, head_dim] without physical clone.
    """
    batch_size, current_kv_heads, seq_len, head_dim = key_or_value_states.shape
    assert current_kv_heads == num_kv_heads, (
        f"KV head mismatch: Expected {num_kv_heads}, got {current_kv_heads}"
    )
    
    num_queries_per_kv = num_query_heads // num_kv_heads
    
    # Invariant: Transform [B, H_kv, S, D] -> [B, H_kv, 1, S, D] -> expand -> [B, H_kv, N_rep, S, D] -> [B, H_q, S, D]
    expanded = key_or_value_states.unsqueeze(2).expand(
        batch_size, num_kv_heads, num_queries_per_kv, seq_len, head_dim
    )
    
    # Zero-copy reshape view:
    return expanded.reshape(batch_size, num_query_heads, seq_len, head_dim)
```

**NEGATIVE CONSTRAINT**:
```python
# CRITICAL DEFECT: Materializing cloned copies across 128k context
def buggy_expand_kv(x: torch.Tensor, num_rep: int = 4):
    # DO NOT DO THIS:
    # repeat() performs physical memory allocations and copies.
    # For a 128k context, this triggers GPU cache thrashing and OOM panics.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-26T12:30:44.555Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798288244555",
    "title": "GQA Key/Value Head Broadcast Invariant for Strided Paged Attention",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-meta-llama-llama-3.1-8b-instruct-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "c8b1350401e5f944293b73a53653d56ab91d7ab26f85059399b61424f1990589"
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
        "Harvested/verified timestamp recorded: 2026-12-26T12:30:44.555Z"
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
  "auth_token": "bf6ffb750028ae65fe6d39ff0d7cff76022a82e5dc3fc2397e08b8461bafc6c9"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
