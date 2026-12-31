# Candidate Directive: [CD-LBVX] Layer-Sensitivity Quantization Asymmetry Invariant for MoE Down-Projections

<!-- PROVENANCE_START
{
  "source_repository": "hf-angelslim-hy4-flash-gguf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-31T23:14:36.277Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-angelslim-hy4-flash-gguf-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-angelslim-hy4-flash-gguf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-31T23:14:36.277Z`  
> **Learning ID**: `LEARN-EVO-hf-angelslim-hy4-flash-gguf-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When constructing hybrid quantized MoE models (`Q4_K_M`, `Q3_K`), the down-projection matrices ($W_{down}$) of routed experts on sensitive layers **MUST** receive higher quantization allocation (e.g., `Q6_K`) than the gate/up projections ($W_{gate}$, $W_{up}$), and this split **MUST** be applied asymmetrically across transformer depth based on empirical layer-sensitivity profiling (e.g., 19 sensitive layers vs. 22 non-sensitive layers in a 41-layer architecture).

**WHY**:
In SwiGLU / MoE blocks:
$$\text{Output} = W_{down} \cdot \left( \text{swish}(W_{gate} \cdot x) \odot (W_{up} \cdot x) \right)$$
The inner dimension of $W_{gate}$ and $W_{up}$ is expanded (often $2.5\times$ to $4\times$ hidden size). Small errors in $W_{gate}$ and $W_{up}$ are attenuated by the non-linear gating operation ($\text{swish}(a) \odot b$), but errors in $W_{down}$ act directly as additive perturbations onto the residual stream. Quantizing $W_{down}$ uniformly at low precision degrades the residual accumulation layer-by-layer. By allocating `Q6_K` to $W_{down}$ on the 19 most critical layers and dropping to `Q4_K` on the remaining 22 layers, model perplexity remains within $0.05$ PPL points of unquantized baseline while saving tens of gigabytes.

**WHEN TO APPLY**:
- Quantizing any deep MoE transformer model with $\ge 32$ layers where VRAM targets demand mixed `Q4`/`Q3` or `Q4`/`Q6` quantization.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import Set

class MoEQuantizationPolicy:
    def __init__(self, total_layers: int, sensitive_layer_indices: Set[int]):
        self.total_layers = total_layers
        self.sensitive_layers = sensitive_layer_indices
        assert len(self.sensitive_layers) < self.total_layers, "All layers cannot be sensitive layers."

    def get_expert_quant_type(self, layer_idx: int, projection_name: str) -> str:
        assert 0 <= layer_idx < self.total_layers, f"Invalid layer index: {layer_idx}"
        
        if projection_name in ("gate_proj", "up_proj"):
            # Gate and Up projections share lower precision
            return "GGML_TYPE_Q4_K"
        
        elif projection_name == "down_proj":
            # Down projection receives Q6_K on sensitive layers, Q4_K on non-sensitive
            if layer_idx in self.sensitive_layers:
                return "GGML_TYPE_Q6_K"
            else:
                return "GGML_TYPE_Q4_K"
        
        raise ValueError(f"Unknown projection name: {projection_name}")

# Hy4-flash 41-layer configuration: 19 sensitive layers, 22 non-sensitive layers
HY4_FLASH_SENSITIVE_LAYERS = {
    0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18
}
policy = MoEQuantizationPolicy(total_layers=41, sensitive_layer_indices=HY4_FLASH_SENSITIVE_LAYERS)
assert policy.get_expert_quant_type(5, "down_proj") == "GGML_TYPE_Q6_K"
assert policy.get_expert_quant_type(25, "down_proj") == "GGML_TYPE_Q4_K"
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Symmetrical quantization across all expert projections regardless of role

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-31T23:14:36.525Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798758876525",
    "title": "Layer-Sensitivity Quantization Asymmetry Invariant for MoE Down-Projections",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-angelslim-hy4-flash-gguf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "abb765b72185656acefdb5030933ba36f8ca937d74a71447847addd9579cb7cb"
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
        "Harvested/verified timestamp recorded: 2026-12-31T23:14:36.525Z"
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
  "auth_token": "8929ee24d29e242c2b28a3c74d5adf55ce9aa49f0cb078214906395356cfbb89"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
