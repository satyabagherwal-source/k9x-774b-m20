# Candidate Directive: [CD-IF16] Tri-Axis MRoPE Coordinate Bounds Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-xiaomimimo-mimo-v2.6-distill-qwen-9b-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-13T13:50:23.709Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-xiaomimimo-mimo-v2.6-distill-qwen-9b-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-xiaomimimo-mimo-v2.6-distill-qwen-9b-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-13T13:50:23.709Z`  
> **Learning ID**: `LEARN-EVO-hf-xiaomimimo-mimo-v2.6-distill-qwen-9b-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When generating multimodal RoPE embeddings where coordinate channels are split across temporal, vertical, and horizontal spatial dimensions (`mrope_section: [T, H, W]`), token serialization pipelines MUST NOT apply rotary frequencies to feature dimensions exceeding the partial rotary threshold $\sum (\text{sections}) \times 2$. Unallocated head channels MUST be passed through unrotated.

**WHY**:
In `MiMo-V2.6-Distill-Qwen-9B`, `head_dim` is $256$, and `partial_rotary_factor` is $0.25$. Only $64$ out of $256$ dimensions accept rotary positional coordinates. The section split $[11, 11, 10]$ accounts for $32$ complex frequency bands ($11 + 11 + 10 = 32$). Applying rotary operations across the remaining $192$ feature dimensions corrupts the non-spatial semantic representations learned during supervised fine-tuning.

**WHEN TO APPLY**:
Applies to any Qwen2-VL / Qwen3-VL / Qwen3.5 MRoPE embedding projector processing mixed text, video, and high-resolution interleaved images.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch

def apply_mrope_interleaved(
    x: torch.Tensor,
    freqs_cis_t: torch.Tensor,
    freqs_cis_h: torch.Tensor,
    freqs_cis_w: torch.Tensor,
    mrope_section: list[int] = [11, 11, 10]
) -> torch.Tensor:
    """
    x: [batch, seq_len, num_heads, head_dim] (head_dim = 256)
    mrope_section: [11, 11, 10] -> Total 32 complex channels (64 real dimensions)
    """
    total_rotary_bands = sum(mrope_section)
    rotary_dim = total_rotary_bands * 2
    
    # 1. Split into rotary slice and pass-through slice
    x_rot = x[..., :rotary_dim]
    x_pass = x[..., rotary_dim:]
    
    # 2. Reshape x_rot into complex pairs
    x_rot_complex = torch.view_as_complex(x_rot.float().reshape(*x_rot.shape[:-1], -1, 2))
    
    # 3. Partition frequency bands according to mrope_section
    sec_t, sec_h, sec_w = mrope_section
    x_t = x_rot_complex[..., :sec_t] * freqs_cis_t[..., :sec_t]
    x_h = x_rot_complex[..., sec_t:sec_t + sec_h] * freqs_cis_h[..., :sec_h]
    x_w = x_rot_complex[..., sec_t + sec_h:sec_t + sec_h + sec_w] * freqs_cis_w[..., :sec_w]
    
    # 4. Concatenate rotated components and flatten back to real representation
    x_rotated_complex = torch.cat([x_t, x_h, x_w], dim=-1)
    x_rotated_real = torch.view_as_real(x_rotated_complex).flatten(-2).to(x.dtype)
    
    # 5. Concatenate rotated and unrotated sections
    return torch.cat([x_rotated_real, x_pass], dim=-1)
```

**NEGATIVE CONSTRAINT**:

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T13:50:23.898Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797169823898",
    "title": "Tri-Axis MRoPE Coordinate Bounds Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-xiaomimimo-mimo-v2.6-distill-qwen-9b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "65af90965286fc0ec1905f9fe5199ac800f1986c7151e101af55745e504b23aa"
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
        "Harvested/verified timestamp recorded: 2026-12-13T13:50:23.898Z"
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
  "auth_token": "c5c0e6bd69bb7bfd3230c2cd4bed49aaae2676a8a682906445f2f3987543e44b"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
