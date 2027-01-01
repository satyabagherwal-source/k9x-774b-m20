# Candidate Directive: [CD-VAB8] Residual Writer Layer Targeting for Representation Ablation

<!-- PROVENANCE_START
{
  "source_repository": "hf-atomicchat-ternary-bonsai-2.5-27b-uncensored-gguf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-01T08:42:13.136Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-atomicchat-ternary-bonsai-2.5-27b-uncensored-gguf-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-atomicchat-ternary-bonsai-2.5-27b-uncensored-gguf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-01T08:42:13.136Z`  
> **Learning ID**: `LEARN-EVO-hf-atomicchat-ternary-bonsai-2.5-27b-uncensored-gguf-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When performing directional ablation (refusal, toxicity, or bias mitigation) in Transformer architectures, modifications MUST be restricted to the intermediate-to-late residual writer matrices (specifically the final third of the network, e.g., layers $\lfloor 0.6 \cdot L \rfloor$ to $\lfloor 0.9 \cdot L \rfloor$) and MUST NOT modify early feature extractors or the final layer-norm/unembedding layers.

**WHY**:
Early layers (0 to $0.6 \cdot L$) encode syntactic parsing, general linguistic representations, and low-level token associations. Ablating vectors in early layers causes catastrophic semantic collapse, increasing perplexity on standard reasoning tasks (e.g., MMLU, GSM8K). The refusal mechanism is predominantly formulated in the late-middle residual stream where the model evaluates intent and writes refusal commitments into the residual stream via down-projections and attention output matrices. By circumscribing changes to layers 27–44 in a ~48-layer network, general reasoning capability is preserved or improved (e.g., MMLU scoring 81.2% vs 80.2% baseline) while dropping refusal rates to 0%.

**WHEN TO APPLY**:
Applies to weight orthogonalization, activation steering, and direct model weight surgery on autoregressive transformer LLMs.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
def select_ablation_layer_indices(total_layers: int = 48) -> range:
    """
    Calculates the exact residual writer intervention window.
    Focuses strictly on late-intermediate representations.
    """
    start_layer = int(total_layers * 0.5625) # e.g., Layer 27 for 48L
    end_layer = int(total_layers * 0.9167)   # e.g., Layer 44 for 48L
    return range(start_layer, end_layer + 1)

def should_ablate_tensor(tensor_name: str, total_layers: int = 48) -> bool:
    target_layers = select_ablation_layer_indices(total_layers)
    # Target only residual writers: mlp down_proj and attention o_proj
    writer_suffixes = ("mlp.down_proj.weight", "self_attn.o_proj.weight")
    
    for layer_idx in target_layers:
        prefix = f"blk.{layer_idx}."
        if tensor_name.startswith(prefix) and any(tensor_name.endswith(s) for s in writer_suffixes):
            return True
    return False
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Sweeping global ablation across all model layers
def bad_global_ablate(all_tensors: dict, refusal_vector: np.ndarray):
    for name, tensor in all_tensors.items():
        # DANGEROUS: Ablating embedding, early attention, or lm_head destroys syntax & coherence
        tensor -= np.dot(tensor, refusal_vector) * refusal_vector
```

**VERIFICATION METHOD**:
Assert via automated test that zero tensors outside the target layers or writer types are touched:
```python
def test_tensor_ablation_scope(modified_tensor_names: list[str]):
    for name in modified_tensor_names:
        parts = name.split(".")
        layer_num = int(parts[1])
        assert 27 <= layer_num <= 44, f"Layer {layer_num} out of safe intervention bounds!"

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-01T08:42:13.363Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798792933363",
    "title": "Residual Writer Layer Targeting for Representation Ablation",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-atomicchat-ternary-bonsai-2.5-27b-uncensored-gguf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "ed58bf5a5fae93afe1b41593ada66cb8123433e48d4b87e2a08a89169d16bc48"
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
        "Harvested/verified timestamp recorded: 2027-01-01T08:42:13.363Z"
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
  "auth_token": "00210501d19870cf4a1d3b89e025c7b07b0b75639d7a4ea4845ee32d48f8582f"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
