# Candidate Directive: [CD-YAHR] Dynamic Mixed-Precision Budget Partitioning via Sensitivity Knapsack

<!-- PROVENANCE_START
{
  "source_repository": "hf-ista-daslab-qwen3.8-27b-gsq-rco-gguf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T10:05:25.646Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-ista-daslab-qwen3.8-27b-gsq-rco-gguf-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-ista-daslab-qwen3.8-27b-gsq-rco-gguf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T10:05:25.646Z`  
> **Learning ID**: `LEARN-EVO-hf-ista-daslab-qwen3.8-27b-gsq-rco-gguf-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When generating quantized model distributions under an aggregate file-size budget, the compiler MUST NOT assign an identical quantization type uniformly across all layer tensors. The quantizer MUST formulate quantization type selection as a Constrained Optimization Knapsack Problem, where tensor assignment $q_i \in \mathcal{Q}$ minimizes aggregate surrogate reconstruction error $\sum_{i} S_i \cdot \|W_i - \hat{W}_i(q_i)\|_F^2$ subject to $\sum_{i} \text{Size}(W_i, q_i) \le \text{Budget}_{\text{total}}$, keeping critical auxiliary heads (Vision Projectors, Multi-Token Prediction Heads) at high bit-depth ($\ge 8$-bit).

**WHY**:
Uniform quantization wastes bits on noise-tolerant feed-forward activations while starving high-rank representations and multimodal projection matrices. Projecting vision tokens through low-bit quantized weights creates severe semantic drift, causing vision hallucination and collapsing the speculative verification accuracy of MTP heads.

**WHEN TO APPLY**:
Applies to any LLM/MLLM quantization pipeline targeting edge or local inference engines (`llama.cpp`, TensorRT-LLM, vLLM, ExLlamaV2) exporting to GGUF, AWQ, or EXL2 formats.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from dataclasses import dataclass
from typing import Dict, List, Tuple
import numpy as np

@dataclass(frozen=True)
class QuantCandidate:
    gguf_type: str
    bits_per_weight: float
    error_metric: float

def solve_tensor_quant_knapsack(
    tensor_sensitivities: Dict[str, float],
    tensor_shapes: Dict[str, Tuple[int, ...]],
    quant_profiles: Dict[str, List[QuantCandidate]],
    max_budget_bytes: int,
    critical_prefixes: Tuple[str, ...] = ("mmproj", "mtp_head", "visual")
) -> Dict[str, str]:
    """
    RCO Knapsack Allocation: Computes the optimal per-tensor GGUF quantization
    type to minimize sensitivity-weighted quantization error within a byte budget.
    """
    selected_types: Dict[str, str] = {}
    remaining_budget = max_budget_bytes
    optimization_tensors: List[str] = []

    # Invariant: Critical multimodal and speculative heads MUST NOT be downquantized
    for name, shape in tensor_shapes.items():
        if any(name.startswith(p) for p in critical_prefixes):
            selected_types[name] = "Q8_0"
            elem_count = int(np.prod(shape))
            # Q8_0 requires 8 bits + scale overhead (approx 8.5 bits/weight)
            allocated_bytes = int(elem_count * 1.0625)
            remaining_budget -= allocated_bytes
        else:
            optimization_tensors.append(name)

    if remaining_budget <= 0:
        raise ValueError("Budget constraint violated by protected tensor isolation.")

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T10:05:25.787Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796465125787",
    "title": "Dynamic Mixed-Precision Budget Partitioning via Sensitivity Knapsack",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-ista-daslab-qwen3.8-27b-gsq-rco-gguf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "d76d6ebcd29422c80f963338674a8dd5d5a59724bdd502b9282f03e2e7653c71"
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
        "Expresses generalized engineering invariants (4 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-05T10:05:25.787Z"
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
  "auth_token": "14cf110e44e7219a178b5365a5e28300d9ddc5e3391e6549eafbe60082fbfcfd"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
