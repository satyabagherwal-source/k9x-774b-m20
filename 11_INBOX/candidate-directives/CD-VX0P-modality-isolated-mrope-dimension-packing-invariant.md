# Candidate Directive: [CD-VX0P] Modality-Isolated MRoPE Dimension-Packing Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-inclusionai-lingsante-3.1-air-vl-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-17T22:59:27.155Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-inclusionai-lingsante-3.1-air-vl-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-inclusionai-lingsante-3.1-air-vl-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-17T22:59:27.155Z`  
> **Learning ID**: `LEARN-EVO-hf-inclusionai-lingsante-3.1-air-vl-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When decomposing Rotary Position Embeddings for interleaved multimodal sequences across 3D dimensions (temporal, height, width), the rotary dimension vector `head_dim * partial_rotary_factor` MUST strictly match the sum of sections in `mrope_section`. Positional indices MUST be broadcast along explicit modality grids without mutating the primary query/key sequence length stride.

**WHY**:
M-RoPE maps textual tokens uniformly across 1D coordinates ($t=i, h=i, w=i$), whereas vision tokens are assigned coordinates corresponding to their actual 3D spatiotemporal grid ($t=\text{frame}, h=\text{row}, w=\text{col}$). If rotary dimensions mismatch (`sum(mrope_section) != rotary_dim`), key-query dot products inject spatial distortion into pure text tokens, breaking medical terminology syntax and entity extraction.

**WHEN TO APPLY**:
Any Vision-Language-Action (VLA) or Vision-Language (VL) architecture supporting both image patches and sequential text tokens within the same sequence cache.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch

def apply_mrope_interleaved(
    q: torch.Tensor, 
    k: torch.Tensor, 
    cos: torch.Tensor, 
    sin: torch.Tensor, 
    mrope_section: list[int]
) -> tuple[torch.Tensor, torch.Tensor]:
    """
    q, k: [Batch, Seq_Len, Num_Heads, Head_Dim]
    cos, sin: [3, Batch, Seq_Len, 1, Rotary_Dim // 2]
    mrope_section: list of length 3 summing to Rotary_Dim // 2
    """
    rotary_dim = sum(mrope_section) * 2
    head_dim = q.shape[-1]
    
    # Invariant assertion
    assert rotary_dim <= head_dim, f"Rotary dim {rotary_dim} exceeds head dim {head_dim}"
    assert len(mrope_section) == 3, "MRoPE section must have exactly 3 components (time, height, width)"
    
    # Split rotary and non-rotary parts
    q_rot, q_pass = q[..., :rotary_dim], q[..., rotary_dim:]
    k_rot, k_pass = k[..., :rotary_dim], k[..., rotary_dim:]
    
    # Split along the 3 spatial-temporal section slices
    # Each section slice controls half the rotary dim per dimension
    sections = [s for s in mrope_section]
    q_rot_chunks = torch.split(q_rot, [2 * s for s in sections], dim=-1)
    k_rot_chunks = torch.split(k_rot, [2 * s for s in sections], dim=-1)
    
    cos_chunks = torch.split(cos, sections, dim=-1)
    sin_chunks = torch.split(sin, sections, dim=-1)
    
    q_out_list = []
    k_out_list = []
    
    for i in range(3):

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T22:59:27.337Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797548367337",
    "title": "Modality-Isolated MRoPE Dimension-Packing Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-inclusionai-lingsante-3.1-air-vl-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "16fad2bc491512bd98851c4e242f6753d5c91c602d0614d4ce75bfa8f82b3272"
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
        "Harvested/verified timestamp recorded: 2026-12-17T22:59:27.337Z"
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
  "auth_token": "6a0d1b18657633e2a657972b865ed85ff7391e8237ae5a8744a3275641ada7e6"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
