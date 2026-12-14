# Candidate Directive: [CD-0KOP] Interleaved Sliding-Window RoPE Boundary Alignment

<!-- PROVENANCE_START
{
  "source_repository": "hf-phocinae-phocinae-largha-150m-v1-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-14T08:44:15.474Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-phocinae-phocinae-largha-150m-v1-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-phocinae-phocinae-largha-150m-v1-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-14T08:44:15.474Z`  
> **Learning ID**: `LEARN-EVO-hf-phocinae-phocinae-largha-150m-v1-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When deploying transformer encoders with hybrid sliding-window and global attention topographies, the position-embedding base frequency ($\theta$) MUST remain strictly uniform across both windowed and full-attention projections, and local sliding-window attention masks MUST explicitly mask bidirectional tokens beyond the local radius $W/2$ on both left and right directions (symmetric windowing) for non-causal encoders.

**WHY**:
In bidirectional masked language architectures (like ModernBERT/mmBERT), asymmetric causal sliding masks break the contextual invariance of bidirectional representations. Differing $\theta$ values between global and local layers induce severe representational misalignment at layer boundaries where local representations are fed into global multi-head attention projections, triggering gradient explosion or downstream classification degradation.

**WHEN TO APPLY**:
Transformers combining global attention (`full_attention`) and windowed attention (`sliding_attention`) with extended RoPE bases ($\theta \ge 100,000$).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch

def construct_bidirectional_sliding_mask(seq_len: int, window_size: int, device: torch.device) -> torch.Tensor:
    """
    Constructs a symmetric bidirectional sliding window attention mask.
    Tokens attend to at most window_size // 2 to the left and window_size // 2 to the right.
    """
    half_window = window_size // 2
    indices = torch.arange(seq_len, device=device)
    # Difference matrix: diff[i, j] = j - i
    diff = indices.unsqueeze(0) - indices.unsqueeze(1)
    # Mask is True where attention is disallowed: |j - i| > half_window
    mask = torch.abs(diff) > half_window
    return mask  # [seq_len, seq_len] boolean mask
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Applying causal lower-triangular sliding window mask to a bidirectional encoder
def construct_broken_encoder_mask(seq_len: int, window_size: int):
    # This destroys bidirectional representation learning for masked tokens!
    mask = torch.triu(torch.ones(seq_len, seq_len), diagonal=1).bool()
    sliding_cutoff = torch.tril(torch.ones(seq_len, seq_len), -window_size).bool()
    return mask | sliding_cutoff # Flawed: prevents bidirectional backward context accumulation
```

**VERIFICATION METHOD**:
Validate mask symmetry via invariant check: `torch.all(mask == mask.T)`.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T08:44:15.672Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797237855672",
    "title": "Interleaved Sliding-Window RoPE Boundary Alignment",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-phocinae-phocinae-largha-150m-v1-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "a5533e361f6e77608fddfe62e5ac8a3833e31ade2ecf2e3d6b6ce4efea21b49b"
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
        "Harvested/verified timestamp recorded: 2026-12-14T08:44:15.672Z"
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
  "auth_token": "ae4abb89653fbc26aa43e5916f9e1c739125a31f9907986890ad3a17806395c8"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
