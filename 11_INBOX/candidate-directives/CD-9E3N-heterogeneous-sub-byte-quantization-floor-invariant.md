# Candidate Directive: [CD-9E3N] Heterogeneous Sub-Byte Quantization Floor Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-cactus-compute-mirage-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-31T10:01:30.061Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-cactus-compute-mirage-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-cactus-compute-mirage-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-31T10:01:30.061Z`  
> **Learning ID**: `LEARN-EVO-hf-cactus-compute-mirage-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When quantizing transformer-based multimodal models below 4 bits (e.g., 2-bit or ternary weight regimes), token embeddings and sparse associative memory routing channels (MHC / Product Key Memory) MUST NOT be quantized below 4 bits. Quantizing these lookup-sensitive structures to 2 bits or lower leads to irrecoverable rank collapse and hash collision explosions.

**WHY**:
Lookup tables (token embeddings and hash-indexed sparse memory slots) do not benefit from matrix multiplication averaging effects. In linear layers ($Y = WX$), quantization noise averages across inner-product summations over vector dimension $D$. In contrast, embedding and memory lookups perform single-row indexing. Truncating weights to 2 bits reduces the representational resolution per coordinate to only 4 discrete states (e.g., $\{-2, -1, 0, +1\}$), destroying lexical distinction in small vocabularies and inducing cross-bucket collisions in hash tables.

**WHEN TO APPLY**:
Apply to any model compression pipeline, low-bit inference engine (e.g., `.cact`, `.gguf`, TensorRT-LLM, AWQ), or custom hardware accelerator deploying sub-4-bit weights.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
# Complete, production-grade mixed-precision quantization dispatcher
from typing import Dict, Any
import torch
import torch.nn as nn

class HeterogeneousBitWidthQuantizer:
    def __init__(self, cact_bits_map: Dict[str, int], default_bits: int = 2):
        self.bits_map = cact_bits_map
        self.default_bits = default_bits
        
        # Enforce structural architectural floor
        assert self.bits_map.get("embedding", self.default_bits) >= 4, (
            "Invariant Violation: Embedding layer bit-width must be >= 4 to prevent semantic collapse"
        )
        assert self.bits_map.get("mhc", self.default_bits) >= 4, (
            "Invariant Violation: Memory-Hash-Channel (MHC) must be >= 4 to prevent hash collision cascades"
        )

    def determine_bit_width(self, layer_name: str) -> int:
        for prefix, bits in self.bits_map.items():
            if prefix in layer_name.lower():
                return bits
        return self.default_bits

    def pack_tensor(self, name: str, weight: torch.Tensor) -> Dict[str, Any]:
        bits = self.determine_bit_width(name)
        if bits == 4:
            return self._pack_4bit_affine(weight)
        elif bits == 2:
            return self._pack_2bit_symmetric(weight)
        raise ValueError(f"Unsupported quantization bitwidth: {bits}")

    @staticmethod
    def _pack_4bit_affine(w: torch.Tensor) -> Dict[str, Any]:
        # Symmetric 4-bit quantization [-8, 7]
        scale = w.abs().max(dim=-1, keepdim=True).values.clamp(min=1e-8) / 7.0
        q_int = torch.clamp(torch.round(w / scale), -8, 7).to(torch.int8)
        # Pack two 4-bit signed ints into a single uint8 byte

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-31T10:01:30.271Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798711290271",
    "title": "Heterogeneous Sub-Byte Quantization Floor Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-cactus-compute-mirage-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "aaa0de7eacaa9960d7eedfffbd4aa5c3c548bc3f5742de9f63596b8ac2b69ba4"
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
        "Harvested/verified timestamp recorded: 2026-12-31T10:01:30.272Z"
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
  "auth_token": "7b01ab5bc6d3506cf20b14bb0361a40a04292f20d6313b0fad6698d8f545da5a"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
