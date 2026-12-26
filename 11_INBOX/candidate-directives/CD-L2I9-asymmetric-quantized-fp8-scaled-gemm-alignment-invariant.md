# Candidate Directive: [CD-L2I9] Asymmetric Quantized FP8 Scaled-GEMM Alignment Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-black-forest-labs-flux.1-dev-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-26T10:44:13.209Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-black-forest-labs-flux.1-dev-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-black-forest-labs-flux.1-dev-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-26T10:44:13.209Z`  
> **Learning ID**: `LEARN-EVO-hf-black-forest-labs-flux.1-dev-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When running large transformer matrix multiplications with FP8 precision (e.g., `torch.float8_e4m3fn` or `torch.float8_e5m2`), any projection weight tensor with asymmetric dimensions **MUST** maintain memory contiguous strides before applying scaling factors, and scale reciprocals **MUST NOT** be applied post-reduction on unpadded tokens.

**WHY**:
Linear projections in MMDiT blocks frequently slice uneven batch-sequence boundaries (e.g., Image tokens $4096$, Text tokens $512$). In FP8 GEMM kernels (e.g., cuBLAS or CUTLASS), non-contiguous row-major slices or unaligned dimension paddings cause implicit fallback to unscaled FP32 casts or silent tensor striding corruptions, producing garbage attention keys and silent NaN generation during softmax computation.

**WHEN TO APPLY**:
All memory-optimized inference and fine-tuning pipelines loading 12B+ parameter DiT weights under 8-bit floating-point representations.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch

def quantize_to_fp8_e4m3(
    tensor: torch.Tensor,
    scale_override: torch.Tensor | None = None
) -> tuple[torch.Tensor, torch.Tensor]:
    """
    Safely quantizes weight/activation matrices to FP8 with hardware alignment checks.
    """
    assert tensor.is_contiguous(), "Tensor must be contiguous before FP8 packing"
    
    # 16-byte alignment invariant for tensor core tiling
    K = tensor.shape[-1]
    assert K % 16 == 0, f"Inner dimension {K} must be divisible by 16 for FP8 tensor cores"

    f8_max = torch.finfo(torch.float8_e4m3fn).max
    if scale_override is None:
        # Avoid zero-division in dynamic scaling
        amax = torch.max(torch.abs(tensor)).clamp(min=1e-12)
        scale = f8_max / amax
    else:
        scale = scale_override

    # Maintain continuous layout invariant
    scaled_tensor = (tensor * scale).clamp(min=-f8_max, max=f8_max)
    fp8_tensor = scaled_tensor.to(torch.float8_e4m3fn).contiguous()
    scale_inv = (1.0 / scale).to(torch.float32)

    return fp8_tensor, scale_inv

def fp8_matmul(
    act: torch.Tensor,          # [M, K] in FP8
    act_scale_inv: torch.Tensor,# [1] in FP32
    weight: torch.Tensor,       # [N, K] in FP8 (transposed)
    weight_scale_inv: torch.Tensor # [1] in FP32
) -> torch.Tensor:
    # Scale correction invariant applied simultaneously with output conversion
    accum = torch._scaled_mm(

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-26T10:44:13.425Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798281853425",
    "title": "Asymmetric Quantized FP8 Scaled-GEMM Alignment Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-black-forest-labs-flux.1-dev-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "cf31548089abf352b9ec471304fdc34ac5a782ebbc460f2c3c12be7fde766a5d"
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
        "Harvested/verified timestamp recorded: 2026-12-26T10:44:13.425Z"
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
  "auth_token": "12fdc0d5d10b4ae16365d5c5081c4746b2e0fb10f9a1d91c0c1cbf5cdce3c38e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
