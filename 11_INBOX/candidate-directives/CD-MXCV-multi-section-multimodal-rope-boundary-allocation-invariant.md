# Candidate Directive: [CD-MXCV] Multi-Section Multimodal RoPE Boundary Allocation Invariant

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
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing 3D Multimodal Rotary Positional Embeddings (M-RoPE) spanning time/page ($T$), height ($H$), and width ($W$), the sum of the dimension segments $\sum \text{section}_i$ MUST strictly equal $\text{head\_dim} \times \text{partial\_rotary\_factor}$. Furthermore, positional offsets MUST be passed as an explicit 3D tensor `[3, Batch, SeqLen]` rather than collapsed into a 1D scalar position.

**WHY**:
In `LensVLM-9B`, $\text{head\_dim} = 256$ and $\text{partial\_rotary\_factor} = 0.25$, defining an active rotary embedding subspace of exactly $256 \times 0.25 = 64$ dimensions. The configuration allocates `mrope_section: [11, 11, 10]`. Because rotary frequency pairs each consume 2 dimensions ($\cos(m\theta)$ and $\sin(m\theta)$), the sum of sections $(11 + 11 + 10) \times 2 = 32 \times 2 = 64$. If token position IDs are collapsed into 1D or sections are misaligned during 2D patch flatten operations, temporal scan lines bleed into spatial coordinates, destroying spatial locality across compressed visual pages.

**WHEN TO APPLY**:
Any multimodal model processing multi-page documents, tiled video frames, or partitioned 2D visual patches where spatial and page-level order must be indexed concurrently.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
def apply_mrope_interleaved(
    q: torch.Tensor, 
    k: torch.Tensor, 
    cos: torch.Tensor, 
    sin: torch.Tensor, 
    mrope_section: list[int]
) -> tuple[torch.Tensor, torch.Tensor]:
    """
    Applies 3D M-RoPE to query and key states.
    q, k: [Batch, Heads, SeqLen, HeadDim]
    cos, sin: [3, Batch, 1, SeqLen, RotaryDim // 2]
    mrope_section: [11, 11, 10] -> sum is 32 (representing 64 actual channels)
    """
    rotary_dim = sum(mrope_section) * 2
    q_rot, q_pass = q[..., :rotary_dim], q[..., rotary_dim:]
    k_rot, k_pass = k[..., :rotary_dim], k[..., rotary_dim:]
    
    # Split rotary channels into the 3 coordinate regimes: T, H, W
    sections = [s * 2 for s in mrope_section] # [22, 22, 20]
    q_splits = torch.split(q_rot, sections, dim=-1)
    k_splits = torch.split(k_rot, sections, dim=-1)
    
    q_out, k_out = [], []
    for dim_idx, (q_s, k_s) in enumerate(zip(q_splits, k_splits)):
        # Extract corresponding cos/sin coordinate grid
        c = cos[dim_idx] # [Batch, 1, SeqLen, Section_Dim // 2]
        s = sin[dim_idx]
        
        # Apply standard complex rotary rotation
        q1, q2 = q_s[..., 0::2], q_s[..., 1::2]
        k1, k2 = k_s[..., 0::2], k_s[..., 1::2]
        
        q_rotated = torch.cat([q1 * c - q2 * s, q1 * s + q2 * c], dim=-1)
        k_rotated = torch.cat([k1 * c - k2 * s, k1 * s + k2 * c], dim=-1)
        
        q_out.append(q_rotated)
        k_out.append(k_rotated)

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T09:28:35.934Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796462915934",
    "title": "Multi-Section Multimodal RoPE Boundary Allocation Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-apple-lensvlm-9b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "a43ce1a35f20a8f714d33f2e81efb8da45d122f9b17c19015b581fcaa4e0a08a"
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
        "Harvested/verified timestamp recorded: 2026-12-05T09:28:35.934Z"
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
  "auth_token": "3fde103cb71bb325bfe20b5f11d1048aa1fefe38b083e11f6bcab49b8ec5202d"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
