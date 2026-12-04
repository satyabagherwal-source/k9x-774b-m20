# Candidate Directive: [CD-CPYR] Fine-Grained 2D-Blocked FP8 Matrix Multiplication with Dynamic Outlier Clamping

<!-- PROVENANCE_START
{
  "source_repository": "hf-deepseek-ai-deepseek-v3.2-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-04T12:48:56.568Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-deepseek-ai-deepseek-v3.2-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-deepseek-ai-deepseek-v3.2-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-04T12:48:56.568Z`  
> **Learning ID**: `LEARN-EVO-hf-deepseek-ai-deepseek-v3.2-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain M

## Original Learning Payload (100% Preserved)
**RULE**:
When dispatching GEMM kernels in low-precision FP8 (`e4m3`), systems MUST segment matrices into discrete 2D spatial blocks (minimum $128 \times 128$) with distinct independent scale tensors in `ue8m0` format, and MUST dynamically compute activation scales per token-block rather than per-tensor. Systems MUST NOT apply global per-tensor scaling or dynamic token quantization without block-aligned dimension padding.

**WHY**:
FP8 (`e4m3`) provides only 3 mantissa bits and 4 exponent bits (dynamic range: $[-448, 448]$). In large models ($>60$B parameters, hidden size $7168$), activation outliers localized to specific channels or sequence tokens cause catastrophic precision loss under global scaling. Dividing tensors into $128 \times 128$ blocks limits outlier dynamic range degradation strictly to individual micro-tiles, preventing numerical collapse across unrelated hidden dimensions.

**WHEN TO APPLY**:
Apply to all low-precision FP8 linear projections, expert GEMMs, and attention projections where activation dynamic ranges exceed 16-bit boundaries or channel variance exceeds $10^3$.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn

class FP8BlockQuantizedLinear(nn.Module):
    """
    Implements 2D block-level quantized linear layer adhering to
    DeepSeek-V3.2 micro-architectural invariants (block size 128x128).
    """
    def __init__(self, in_features: int, out_features: int, block_size: int = 128):
        super().__init__()
        assert in_features % block_size == 0, f"in_features {in_features} must align to {block_size}"
        assert out_features % block_size == 0, f"out_features {out_features} must align to {block_size}"
        
        self.in_features = in_features
        self.out_features = out_features
        self.block_size = block_size
        
        # Statically packed FP8 weights (out_features, in_features)
        self.register_buffer(
            "weight_fp8", 
            torch.empty((out_features, in_features), dtype=torch.float8_e4m3fn)
        )
        # Block-level scale factors (UE8M0 equivalent represented via fp32/bf16 buffer)
        self.register_buffer(
            "weight_scale", 
            torch.empty((out_features // block_size, in_features // block_size), dtype=torch.float32)
        )

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        orig_shape = x.shape
        x_2d = x.view(-1, self.in_features)
        M, K = x_2d.shape
        N = self.out_features
        
        # Dynamic activation block-quantization: pad M to multiples of block_size if needed
        pad_m = (self.block_size - (M % self.block_size)) % self.block_size
        if pad_m > 0:
            x_2d = torch.nn.functional.pad(x_2d, (0, 0, 0, pad_m), mode='constant', value=0.0)

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-04T12:48:56.688Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796388536688",
    "title": "Fine-Grained 2D-Blocked FP8 Matrix Multiplication with Dynamic Outlier Clamping",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-deepseek-ai-deepseek-v3.2-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "4dd462dc4c6e77db5e230f9b833de1ea1b6e2fed528baa0bafdd968e9dbe489a"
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
        "Harvested/verified timestamp recorded: 2026-12-04T12:48:56.688Z"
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
  "auth_token": "f4da1f6aaab808d832adc191f63f15ffbaf80013b48851ba1c15ae31567f1587"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
