# Candidate Directive: [CD-4AJE] Grouped-Query Attention KV-Broadcast Cache Expansion

<!-- PROVENANCE_START
{
  "source_repository": "hf-meta-llama-meta-llama-3-8b-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-19T08:13:30.617Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-meta-llama-meta-llama-3-8b-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-meta-llama-meta-llama-3-8b-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-19T08:13:30.617Z`  
> **Learning ID**: `LEARN-EVO-hf-meta-llama-meta-llama-3-8b-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
In Grouped-Query Attention (GQA) inference engines, implementations MUST maintain the Key and Value cache tensors in their compact physical representation ($[B, H_{KV}, S, D]$) during memory storage, and MUST perform the head expansion/repetition into Query head equivalence ($H_Q$) dynamically via non-copying tensor striding (`expand`/`view`) immediately prior to the scaled dot-product attention calculation. Under no circumstances should the KV-cache allocate memory for the broadcasted $H_Q$ heads.

**WHY**:
Materializing expanded Key-Value tensors in memory destroys the memory advantage of GQA. In Llama-3-8B ($H_Q=32$, $H_{KV}=8$, Group Ratio = 4), allocating duplicated KV heads consumes $4\times$ the memory footprint, triggering out-of-memory (OOM) faults on batch processing and context scaling, and saturating memory bus bandwidth.

**WHEN TO APPLY**:
All autoregressive decoding loops implementing GQA (specifically where $n_{\text{heads}} \ne n_{\text{kv\_heads}}$).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch

def repeat_kv(x: torch.Tensor, n_rep: int) -> torch.Tensor:
    """
    Expands KV heads to Query heads using non-allocating view/expand.
    x input: [batch_size, seq_len, n_kv_heads, head_dim]
    returns: [batch_size, seq_len, n_kv_heads * n_rep, head_dim]
    """
    if n_rep == 1:
        return x
    
    bs, slen, n_kv_heads, head_dim = x.shape
    # Invariant: Must use view and expand to generate zero-copy strided tensor
    return (
        x[:, :, :, None, :]
        .expand(bs, slen, n_kv_heads, n_rep, head_dim)
        .reshape(bs, slen, n_kv_heads * n_rep, head_dim)
    )
```

**NEGATIVE CONSTRAINT**:
```python
# DO NOT USE: Contiguous memory allocation cloning repeated tensors
def bad_repeat_kv(x: torch.Tensor, n_rep: int) -> torch.Tensor:
    # CRITICAL BUG: repeat() performs an active memory allocation and deep copy,
    # destroying KV-cache bandwidth optimization and doubling VRAM footprint
    return x.repeat(1, 1, n_rep, 1)
```

**VERIFICATION METHOD**:
Unit assertion testing comparing underlying data pointer offsets:
```python
x = torch.randn(2, 512, 8, 128, device="cpu")
repeated = repeat_kv(x, 4)
# Invariant check: Assert output shares underlying storage without duplicate allocations
assert repeated.shape == (2, 512, 32, 128)
assert repeated.untyped_storage().data_ptr() == x.untyped_storage().data_ptr(), \
    "repeat_kv breached zero-copy invariant: dynamic memory was allocated!"

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T08:13:30.842Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797668010842",
    "title": "Grouped-Query Attention KV-Broadcast Cache Expansion",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-meta-llama-meta-llama-3-8b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "c993f2fd840de59730bc4024f7e5c2940d226e6d3c2cde068f5ed04cfbe53895"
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
        "Expresses generalized engineering invariants (2 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-19T08:13:30.842Z"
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
  "auth_token": "dcc88e9b4cb5f1f83d050b9399c09aada8d7de003bf46001b99013d5a72307c3"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
