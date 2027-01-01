# Candidate Directive: [CD-LTAN] Shared Weight Immutability & Single-Quantization Invariant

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
When quantizing models featuring recurrent execution loops or parameter-tying (looped layers sharing identical weights across multiple execution passes), the quantization optimizer **MUST NOT** assign distinct quantization grids or independent quantization passes to shared weight tensors. The weight tensor **MUST** be treated as a single physical entity whose sensitivity metric is calculated as the accumulated gradient or Hessian trace across all loop iterations.

**WHY**:
In looped architectures (e.g., Inkling-2-Mini looping layers 6–17 three times), assigning different quantizations to the same tensor across iterations is impossible without allocating extra parameters, destroying the parameter-efficiency advantage of looped models. Furthermore, if the sensitivity calculation measures only a single pass ($T=1$), the quantization noise will compound threefold ($T=3$), resulting in runaway token divergence in autoregressive generation.

**WHEN TO APPLY**:
Apply to any model compilation, export, or quantization pipeline targeting looped Transformers, Universal Transformers, recurrent state-space models (SSMs), or models with tied input/output embeddings.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
from typing import Dict, List, Set

class LoopedWeightSensitivityAccumulator:
    """
    Accumulates sensitivity across looped forward passes to prevent
    under-quantization of recurrently executed tensors.
    """
    def __init__(self, shared_tensor_mapping: Dict[str, str]):
        # Map: physical_tensor_name -> canonical_shared_id
        self.tensor_to_canonical = shared_tensor_mapping
        self.accumulated_hessian_trace: Dict[str, float] = {}
        self.tensor_shapes: Dict[str, torch.Size] = {}

    def record_pass_sensitivity(
        self, 
        tensor_name: str, 
        weight: torch.Tensor, 
        gradient: torch.Tensor
    ) -> None:
        if weight.shape != gradient.shape:
            raise ValueError(
                f"Shape mismatch: weight {weight.shape} vs grad {gradient.shape} on {tensor_name}"
            )
        
        canonical_id = self.tensor_to_canonical.get(tensor_name, tensor_name)
        # Compute empirical diagonal Fisher / Hessian trace proxy: E[g^2]
        with torch.no_grad():
            pass_trace = torch.sum(gradient.detach().pow(2)).item()

        if canonical_id not in self.accumulated_hessian_trace:
            self.accumulated_hessian_trace[canonical_id] = 0.0
            self.tensor_shapes[canonical_id] = weight.shape

        # Invariant: Accumulate across all recurrence loops
        self.accumulated_hessian_trace[canonical_id] += pass_trace

    def get_canonical_sensitivity(self, canonical_id: str) -> float:

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-01T07:10:52.558Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798787452558",
    "title": "Shared Weight Immutability & Single-Quantization Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-ista-daslab-inkling-2-mini-gsq-rco-gguf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "556964dd745f1c5cf11d820f3d3a12653553f5a0e06eb69b02d693f23b42bf17"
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
        "Harvested/verified timestamp recorded: 2027-01-01T07:10:52.558Z"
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
  "auth_token": "3e3118d4795631ffb76c4875e380ea518e5aa76304f792a9505b4743cf263fa1"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
