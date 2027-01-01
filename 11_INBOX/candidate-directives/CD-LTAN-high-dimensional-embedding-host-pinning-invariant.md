# Candidate Directive: [CD-LTAN] High-Dimensional Embedding Host-Pinning Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-ista-daslab-inkling-2-mini-gsq-rco-gguf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-01T07:10:52.400Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-ista-daslab-inkling-2-mini-gsq-rco-gguf-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-ista-daslab-inkling-2-mini-gsq-rco-gguf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-01T07:10:52.400Z`  
> **Learning ID**: `LEARN-EVO-hf-ista-daslab-inkling-2-mini-gsq-rco-gguf-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
Quantization pipelines producing non-uniform GGUF binaries **MUST** preserve the token embedding tensor (`token_embd.weight`) in high-precision (BF16 or FP16) whenever the deployment runtime stores the embedding table in CPU host memory (via `mmap`) rather than device VRAM. Down-quantizing embeddings to sub-4-bit formats under the assumption of VRAM savings **MUST NOT** be performed when host RAM offloading is active.

**WHY**:
In `llama.cpp` and derived runtimes, input token lookup (`token_embd.weight`) runs once per prompt token and is evaluated on host memory or loaded via zero-copy mmap. Sub-4-bit quantization (e.g., IQ2_S, Q2_K) of high-cardinality vocabularies causes catastrophic degradation in input representation geometry without yielding VRAM reduction. Compressing token embeddings saves disk space at the cost of massive perplexity penalties, while offering zero operational VRAM savings.

**WHEN TO APPLY**:
Any LLM quantization procedure generating formats for GGUF/`llama.cpp` inference where the embedding tensor is not mapped to accelerator VRAM or where vocabulary size ($V \ge 128\text{k}$) makes embedding lookup a non-VRAM bottleneck.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import Dict, Any

def enforce_embedding_retention_policy(
    tensor_name: str,
    original_dtype: str,
    target_bpw_budget: float,
    runtime_vram_offload: bool
) -> str:
    """
    Enforces high-precision retention for embedding tensors when host-backed.
    """
    EMBEDDING_TENSOR_NAMES = {
        "token_embd.weight",
        "model.embed_tokens.weight",
        "transformer.wte.weight"
    }
    
    # If the tensor is an embedding table, ignore down-quantization schedule
    if tensor_name in EMBEDDING_TENSOR_NAMES:
        # BF16 or FP16 is strictly required
        if original_dtype in ("BF16", "FP16"):
            return original_dtype
        return "FP16"
        
    # Standard tensors proceed to RCO rate-distortion search
    return select_rco_quant_type(tensor_name, target_bpw_budget)

def select_rco_quant_type(tensor_name: str, budget: float) -> str:
    # Allocation logic for internal layers
    return "IQ2_S" if budget <= 2.75 else "IQ3_S"
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Blanket quantizer treats token_embd.weight as just another tensor
# in the bpw optimization pool, crushing vocabulary tokens into 2-bit grids.
def quantize_all_tensors(tensors: Dict[str, torch.Tensor], target_type: str):
    return {name: quantize(tensor, target_type) for name, tensor in tensors.items()}

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-01T07:10:52.559Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798787452559",
    "title": "High-Dimensional Embedding Host-Pinning Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-ista-daslab-inkling-2-mini-gsq-rco-gguf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "6b2eecb5f44051668f5c0fefa5727f4d4442b65a5d2fab8fd480049e60a337f3"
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
        "Harvested/verified timestamp recorded: 2027-01-01T07:10:52.559Z"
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
  "auth_token": "3f2656cf5bf2404a82357792384ccbec3d92aac0d36c605a3004049c02a15ea9"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
