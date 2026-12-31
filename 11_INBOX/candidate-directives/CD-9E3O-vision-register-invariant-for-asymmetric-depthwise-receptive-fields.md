# Candidate Directive: [CD-9E3O] Vision Register Invariant for Asymmetric Depthwise Receptive Fields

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
When combining ultra-wide 1D horizontal spatial convolutions (`hconv_kernel >= 33`) with vision attention layers, the vision feature sequence MUST include non-spatial register tokens (`registers >= 4`) prepended to the visual sequence before cross-attention or autoregressive decoding.

**WHY**:
Wide horizontal 1D convolutions (`hconv_kernel: 65`) generate massive directional receptive fields that smear contextual activation across the image canvas. At image boundaries and homogeneous background patches, standard attention softmax operations are forced to assign probability mass to uninformative background tokens. This produces extreme numeric outliers (attention sinks). Prepending dedicated register tokens allows the self-attention mechanism to store surplus attention weights into neutral register representations, preventing feature distortion in the detection and reading heads.

**WHEN TO APPLY**:
Any Vision-Language or Vision-OCR encoder utilizing large kernel convolutions (e.g., ConvNeXt kernels, horizontal 1D scanning kernels, or hybrid CNN-ViT backbones).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn

class HybridVisionEncoderWithRegisters(nn.Module):
    def __init__(self, dim: int = 512, num_registers: int = 4, hconv_k: int = 65):
        super().__init__()
        self.dim = dim
        self.num_registers = num_registers
        
        # 1D Horizontal Convolution for scanline aggregation
        self.hconv = nn.Conv2d(
            dim, dim, 
            kernel_size=(1, hconv_k), 
            padding=(0, hconv_k // 2), 
            groups=dim
        )
        self.grn = nn.LayerNorm(dim)
        
        # Learnable Register Tokens to absorb background attention sink energy
        self.registers = nn.Parameter(torch.empty(1, num_registers, dim))
        nn.init.normal_(self.registers, std=0.02)

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        # x shape: [B, C, H, W]
        x_conv = self.hconv(x)
        B, C, H, W = x_conv.shape
        # Flatten spatial dimensions to sequence: [B, H*W, C]
        spatial_tokens = x_conv.permute(0, 2, 3, 1).reshape(B, H * W, C)
        spatial_tokens = self.grn(spatial_tokens)
        
        # Expand register tokens to match batch size
        reg_tokens = self.registers.expand(B, -1, -1)
        
        # Prepend registers to spatial tokens
        # Output: [B, num_registers + (H*W), C]
        out_tokens = torch.cat([reg_tokens, spatial_tokens], dim=1)
        return out_tokens
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-31T10:01:30.275Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798711290275",
    "title": "Vision Register Invariant for Asymmetric Depthwise Receptive Fields",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-cactus-compute-mirage-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "a42e32f8dcfa9a9357b9b4af4d6ac6e64308974438789912fe2b6a5d8217962b"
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
        "Harvested/verified timestamp recorded: 2026-12-31T10:01:30.275Z"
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
  "auth_token": "2245c1d9fde6f309209ee901de876e8e5ae8107263d15965fc6caf0ef459d24d"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
