# Candidate Directive: [CD-2B2W] Selective Upper-Hemisphere Subspace Weight Ablation

<!-- PROVENANCE_START
{
  "source_repository": "hf-xtools-at-deepseek-v4-pro-qwen3.5-4b-uncensored-heretic-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-23T12:02:35.865Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-xtools-at-deepseek-v4-pro-qwen3.5-4b-uncensored-heretic-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-xtools-at-deepseek-v4-pro-qwen3.5-4b-uncensored-heretic-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-23T12:02:35.865Z`  
> **Learning ID**: `LEARN-EVO-hf-xtools-at-deepseek-v4-pro-qwen3.5-4b-uncensored-heretic-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When performing directional refusal ablation (abliteration/ARA) on generative models, directional projections MUST NOT be applied to early sequence representation layers ($0 \le \text{layer} < \frac{N}{2}$). Ablation MUST be restricted to the upper hemisphere layers ($\frac{N}{2} \le \text{layer} < N$), and the behavioral retention projection factor ($\alpha_{\text{preserve}}$) MUST satisfy $\alpha_{\text{preserve}} \ge 0.95$.

**WHY**:
Early layers encode fundamental syntactic, structural, and low-level semantic tokens (as well as visual spatial latents in vision-language models). Applying rank ablation or projection subtraction across layers $0 \le i < 16$ disrupts low-level token representations, degrading reasoning, instruction following, and mathematical decomposition. Restricting ablation to layers $16 \le i \le 32$ isolates the high-level policy refusal heads without corrupting latent feature representations.

**WHEN TO APPLY**:
Post-training safety steering, refusals de-tuning, or specific behavioral unlearning in deep transformer stacks ($N \ge 24$ layers).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch

@torch.no_grad()
def apply_upper_hemisphere_ara(
    model: torch.nn.Module,
    refusal_vector: torch.Tensor,       # [hidden_size]
    start_layer: int = 16,
    end_layer: int = 32,
    preserve_weight: float = 0.9854,
    steer_weight: float = 0.0002,
    overcorrect_weight: float = 0.6587
) -> None:
    assert 0 <= start_layer < end_layer, "Invalid layer boundaries"
    assert preserve_weight >= 0.95, "Preserve weight below safety baseline degrades STEM reasoning"
    
    # Normalize steering vector
    v = refusal_vector / torch.norm(refusal_vector, p=2)
    v = v.to(dtype=torch.float32)
    
    # Projection operator P = v * v^T
    projection = torch.outer(v, v)
    
    for idx in range(start_layer, end_layer):
        layer = model.text_model.layers[idx]
        
        # Target MLP down-projection or attention output projection where policy choices resolve
        target_weight = layer.mlp.down_proj.weight # [hidden_size, intermediate_size]
        orig_dtype = target_weight.dtype
        w = target_weight.to(torch.float32)
        
        # ARA Formulation: W' = alpha * W - beta * (P @ W) * gamma
        w_projected = torch.matmul(projection, w)
        w_modified = (preserve_weight * w) - ((steer_weight * overcorrect_weight) * w_projected)
        
        target_weight.copy_(w_modified.to(orig_dtype))
```

**NEGATIVE CONSTRAINT**:

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-23T12:02:36.055Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798027356055",
    "title": "Selective Upper-Hemisphere Subspace Weight Ablation",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-xtools-at-deepseek-v4-pro-qwen3.5-4b-uncensored-heretic-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "13f2799670a7cd3c2b23e4fa15ff4edd6632704e1131a922b36b76e7f0e510f8"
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
        "Harvested/verified timestamp recorded: 2026-12-23T12:02:36.055Z"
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
  "auth_token": "29661572f382e4e585fe285e7136fd889d5cb945f0af9f5179db04661688791d"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
