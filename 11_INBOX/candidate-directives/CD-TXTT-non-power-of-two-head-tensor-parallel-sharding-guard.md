# Candidate Directive: [CD-TXTT] Non-Power-of-Two Head Tensor-Parallel Sharding Guard

<!-- PROVENANCE_START
{
  "source_repository": "hf-nanbeige-nanbeige4.3-33b-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T12:26:23.298Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-nanbeige-nanbeige4.3-33b-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-nanbeige-nanbeige4.3-33b-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T12:26:23.298Z`  
> **Learning ID**: `LEARN-EVO-hf-nanbeige-nanbeige4.3-33b-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
Distributed serving harnesses running Grouped-Query Attention where the head-to-group ratio $H_Q / H_{KV} \neq 2^k$ MUST assert that the Tensor Parallelism degree ($TP$) satisfies:
$$TP \le H_{KV} \quad \text{AND} \quad (H_Q \pmod{TP} == 0) \quad \text{AND} \quad (H_{KV} \pmod{TP} == 0)$$
System runtimes MUST reject any cluster allocation that violates these divisibility conditions before initializing collective communicators (`torch.distributed`).

**WHY**:
For `Nanbeige4.3-33B`, $H_Q = 56$ and $H_{KV} = 8$. The query-to-KV ratio is $56 / 8 = 7$. If an orchestration cluster attempts to run standard $16$-way tensor parallelism ($TP=16$), $56 / 16 = 3.5$ and $8 / 16 = 0.5$. In standard columnar/row parallel projection implementations (Megatron-LM, vLLM), fractional head allocations cause runtime dimension mismatch crashes inside tensor slicing operations (`torch.chunk` or `torch.split`) during linear weight sharding across ranks.

**WHEN TO APPLY**:
Multi-GPU cluster deployment manifests, Slurm initialization scripts, and inference server initialization hooks (vLLM engine configurations).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
def validate_tp_geometry(num_attention_heads: int, num_kv_heads: int, tp_degree: int) -> None:
    """
    Validates cluster tensor parallel distribution constraints for asymmetric GQA.
    """
    if num_kv_heads % tp_degree != 0:
        raise ValueError(
            f"Invalid TP degree ({tp_degree}): num_kv_heads ({num_kv_heads}) "
            f"must be perfectly divisible by TP degree. Allowed TP: "
            f"{[i for i in range(1, num_kv_heads + 1) if num_kv_heads % i == 0 and num_attention_heads % i == 0]}"
        )
    if num_attention_heads % tp_degree != 0:
        raise ValueError(
            f"Invalid TP degree ({tp_degree}): num_attention_heads ({num_attention_heads}) "
            f"must be perfectly divisible by TP degree."
        )
        
# Production assertion run before cluster allocation:
validate_tp_geometry(num_attention_heads=56, num_kv_heads=8, tp_degree=8) # PASSES (7 Q-heads, 1 KV-head / GPU)
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Blindly setting TP=16 for a 16xH100 node without validating head count divisibility
# Launches distributed run that fails halfway through weight transfer
# with: "RuntimeError: split_size must be positive and smaller than tensor dimension"
```

**VERIFICATION METHOD**:
CI/CD pre-launch unit test verifying all valid TP degrees:
```python
def test_valid_tp_splits():
    H_Q, H_KV = 56, 8
    valid_tp = [tp for tp in [1, 2, 4, 8, 16, 32] if (H_KV % tp == 0 and H_Q % tp == 0)]
    assert valid_tp == [1, 2, 4, 8], f"Permissible TP set corrupted: {valid_tp}"
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T12:26:23.488Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797423983488",
    "title": "Non-Power-of-Two Head Tensor-Parallel Sharding Guard",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-nanbeige-nanbeige4.3-33b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "7d90397a8e5dcbadcf8cd1a5d1edab94d8394a56a3510a74e9d85802436ed0b6"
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
      "score": 0.8,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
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
        "Harvested/verified timestamp recorded: 2026-12-16T12:26:23.488Z"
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
  "auth_token": "2198932003aaf44014896b2a6bf4f17718ee6b9d4d73829a2063a5ad37fcea55"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
