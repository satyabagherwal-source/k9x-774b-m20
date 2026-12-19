# Candidate Directive: [CD-RP1K] Guidance Scale Bypass Invariant in Step-Distilled Rectified Flow Models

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
Pipelines executing inference on step-distilled rectified flow models (such as `FLUX.1-schnell`) MUST explicitly bypass the Classifier-Free Guidance (CFG) computation graph. They MUST NOT instantiate duplicate batch tensors for unconditional negative prompts and MUST NOT pass a non-zero guidance scale scalar to the conditioning modules.

**WHY**:
Step distillation collapses the trajectory vector field into deterministic trajectories where $v_\theta(x_t, t)$ encodes the trajectory directly toward the conditional target without guidance extrapolation. Applying CFG ($v_{\text{guided}} = v_{\text{uncond}} + s \cdot (v_{\text{cond}} - v_{\text{uncond}})$) triggers catastrophic over-saturation, spatial frequency explosion, and doubles VRAM consumption unnecessarily, leading to out-of-memory (OOM) failures on target inference GPUs.

**WHEN TO APPLY**:
All inference loops, serving backends, and pipeline wrappers targeting distilled single-step or few-step Flow Matching / Rectified Flow checkpoints.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
def prepare_flow_latents_and_cond(
    model_type: str,
    prompt_embeds: torch.Tensor,
    neg_prompt_embeds: torch.Tensor | None,
    guidance_scale: float
) -> tuple[torch.Tensor, float | None]:
    """
    Enforces structural elimination of negative conditioning branches on distilled models.
    """
    if model_type == "schnell":
        # Force hard-bypass of negative prompts and guidance embedding
        if guidance_scale != 0.0 and guidance_scale != 1.0:
            logger.warning("Schnell does not support guidance. Forcing guidance_scale to 0.0")
        return prompt_embeds, None
    elif model_type == "dev":
        # Dev model accepts guidance modulation scalar
        return prompt_embeds, guidance_scale
    else:
        raise ValueError(f"Unknown model variant: {model_type}")
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Naively duplicating batch dimension for CFG in Schnell pipelines
batch_size = prompt_embeds.shape[0]
# Allocating 2x memory and calculating unguided forward pass on distilled model
combined_embeds = torch.cat([neg_prompt_embeds, prompt_embeds], dim=0) # WASTE & DISTORTION
v_pred = model(x_t_duplicated, combined_embeds, t)
v_uncond, v_cond = v_pred.chunk(2)
v_final = v_uncond + 7.5 * (v_cond - v_uncond) # DESTROYS IMAGE COMPLETELY
```

**VERIFICATION METHOD**:
Assert via automated unit test that no backward pass or inference step inside the `schnell` pipeline invokes tensor concatenation with size $2 \times B$:
```python
def test_schnell_batch_size_contract(pipeline):
    prompt = "a cinematic photograph of a mountain"
    with torch.no_grad():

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
    "title": "Guidance Scale Bypass Invariant in Step-Distilled Rectified Flow Models",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-black-forest-labs-flux.1-schnell-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "75a1d338e40f8d319eda2bb381b2bab492da1e37f5f0018eab7106df80c73183"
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
  "auth_token": "3fdee8dc23a0c5bd5309ae4d265339ff98945f1d54d53fc0897b1aa960cd93dc"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
