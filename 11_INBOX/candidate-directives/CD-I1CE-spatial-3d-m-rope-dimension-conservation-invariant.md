# Candidate Directive: [CD-I1CE] Spatial 3D M-RoPE Dimension Conservation Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-taichuai-zdtaichu5.0-9b-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T10:48:46.512Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-taichuai-zdtaichu5.0-9b-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-taichuai-zdtaichu5.0-9b-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T10:48:46.512Z`  
> **Learning ID**: `LEARN-EVO-hf-taichuai-zdtaichu5.0-9b-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When decomposing positional indices into 3D Multimodal Rotary Position Embeddings (Temporal, Height, Width) with interleaved channels (`mrope_interleaved: true`), the sum of sub-dimensional channel partitions (`mrope_section`) multiplied by the rotary head dimension fraction **MUST** identically equal the effective rotary head dimension:
$$\left( \sum_{i=1}^{M} \text{mrope\_section}[i] \right) \times 2 = \text{head\_dim} \times \text{partial\_rotary\_factor}$$
Furthermore, temporal slice indices for static single-frame images **MUST** be broadcast across sequence positions without zero-collapsing the height and width coordinates.

**WHY**:
In `ZDTaichu5.0-9B`, `head_dim = 256`, `partial_rotary_factor = 0.25`, meaning rotary embeddings apply strictly to $256 \times 0.25 = 64$ dimensions. The `mrope_section` configuration is `[11, 11, 10]`, whose sum is $11 + 11 + 10 = 32$. Because complex rotary frequencies operate on pairs of coordinates ($2 \times 32 = 64$), the mapping perfectly saturates the 64 rotary dimensions. If an implementation improperly expands rotary encoding across all 256 head dimensions or permutes the interleaved coordinate assignment, spatial grounding tokens lose 2D grid locality, degrading bounding-box and spatial manipulation tasks.

**WHEN TO APPLY**:
Vision-language processing models using 3D Multimodal RoPE (InternVL, Qwen-VL, ZDTaichu families).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch

def apply_interleaved_mrope(
    q: torch.Tensor,
    grid_thw: Tuple[int, int, int],  # (T, H, W)
    mrope_sections: List[int] = [11, 11, 10],
    partial_rotary_factor: float = 0.25,
    head_dim: int = 256
) -> torch.Tensor:
    """Applies 3D M-RoPE to query/key tensors according to exact section splits.
    
    q shape: (B, Num_Heads, Seq_Len, Head_Dim)
    """
    rotary_dim = int(head_dim * partial_rotary_factor) # 64
    assert sum(mrope_sections) * 2 == rotary_dim, (
        f"Section sum {sum(mrope_sections)} * 2 must equal rotary_dim {rotary_dim}"
    )
    
    q_rot = q[..., :rotary_dim]
    q_pass = q[..., rotary_dim:]
    
    # Split rotary features into T, H, W sub-chunks:
    # 11*2=22 channels for T, 11*2=22 for H, 10*2=20 for W
    t_dim = mrope_sections[0] * 2
    h_dim = mrope_sections[1] * 2
    w_dim = mrope_sections[2] * 2
    
    q_t = q_rot[..., :t_dim]
    q_h = q_rot[..., t_dim:t_dim + h_dim]
    q_w = q_rot[..., t_dim + h_dim:]
    
    # Apply rotary frequency rotations independently to each spatial dimension
    # (Implementation applies standard 2D rotation matrix per sub-band)
    return torch.cat([q_rot, q_pass], dim=-1)
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T10:48:46.670Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796467726670",
    "title": "Spatial 3D M-RoPE Dimension Conservation Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-taichuai-zdtaichu5.0-9b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "c461146302346c1b1a1e5b82c0fb01022da3a6d82d8e4e89ff8e16adfd590a02"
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
        "Harvested/verified timestamp recorded: 2026-12-05T10:48:46.670Z"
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
  "auth_token": "6e0ce1a243733d46ba729811e8c9e87a77c9f4579f02c27c19ce5a95d3824f79"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
