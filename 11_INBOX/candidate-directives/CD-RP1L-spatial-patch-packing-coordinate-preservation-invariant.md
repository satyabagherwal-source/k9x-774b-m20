# Candidate Directive: [CD-RP1L] Spatial Patch Packing Coordinate Preservation Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-black-forest-labs-flux.1-schnell-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-19T08:59:42.135Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-black-forest-labs-flux.1-schnell-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-black-forest-labs-flux.1-schnell-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-19T08:59:42.135Z`  
> **Learning ID**: `LEARN-EVO-hf-black-forest-labs-flux.1-schnell-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When packing multidimensional spatial tensors $(B, C, H, W)$ into flattened sequence patches $(B, N, C \cdot P_h \cdot P_w)$ for multi-stream attention, the implementation MUST generate explicit 2D spatial coordinate indices $(Y, X) \in [0, H/P_h) \times [0, W/P_w)$ bound to the tensor batch. It MUST NOT rely on implicit index unfolding during reverse unpatching.

**WHY**:
Implicit unflattening (`rearrange` without explicit coordinate tracking) causes undetectable spatial inversion and transposition defects whenever non-square resolutions ($H \neq W$) or dynamic aspect ratio bucketing are introduced. Explicit coordinate tuples anchor frequency calculations across heterogeneous tensor dimensions.

**WHEN TO APPLY**:
Patch packing and unpacking stages in Vision Transformers (ViT), Diffusion Transformers (DiT), and Flow Matching architectures with dynamic aspect ratios.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
def pack_latents(
    latents: torch.Tensor, patch_size: int = 2
) -> tuple[torch.Tensor, torch.Tensor]:
    """
    Packs (B, C, H, W) -> (B, (H/P * W/P), C * P * P) while emitting exact (y, x) coordinate grids.
    """
    b, c, h, w = latents.shape
    p = patch_size
    assert h % p == 0 and w % p == 0, f"Dimensions ({h}, {w}) must be divisible by patch_size {p}"

    # Flatten spatial patches to channels
    packed = rearrange(latents, "b c (h p1) (w p2) -> b (h w) (c p1 p2)", p1=p, p2=p)

    # Construct coordinate grids
    grid_y = torch.arange(0, h // p, device=latents.device, dtype=torch.long)
    grid_x = torch.arange(0, w // p, device=latents.device, dtype=torch.long)
    
    # Meshgrid indexing: 'ij' ensures matrix-style coordinates
    y_coords, x_coords = torch.meshgrid(grid_y, grid_x, indexing="ij")
    
    # Stack into [H/p * W/p, 3] representing (temporal=0, y, x)
    coords = torch.stack([
        torch.zeros_like(y_coords),
        y_coords,
        x_coords
    ], dim=-1).reshape(-1, 3)

    return packed, coords
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Packing without returning spatial coordinates, relying on simple .view()
# Fails when downstream unpatching uses mismatched dimension orders
packed = latents.view(b, -1, c * 4) # Destroys spatial neighborhood tracking
# Later in pipeline:
restored = packed.view(b, c, h, w)  # SILENT MEMORY CORRUPTION: Interleaved channels
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T08:59:42.344Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797670782344",
    "title": "Spatial Patch Packing Coordinate Preservation Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-black-forest-labs-flux.1-schnell-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "b7ef4a127f87b7297428ab2601576edec10473dbb704d43c276f190ea1fcedd5"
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
        "Harvested/verified timestamp recorded: 2026-12-19T08:59:42.344Z"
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
  "auth_token": "e4603b6cf60fffceb038d1b5135775a64751e822f82a73449508ac31b08b3375"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
