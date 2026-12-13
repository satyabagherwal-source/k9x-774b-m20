# Candidate Directive: [CD-HLR6] Dimensionally Locked Mixer Projection Invariants

<!-- PROVENANCE_START
{
  "source_repository": "hf-psrben-visionhope-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-13T16:09:43.881Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-psrben-visionhope-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-psrben-visionhope-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-13T16:09:43.881Z`  
> **Learning ID**: `LEARN-EVO-hf-psrben-visionhope-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
In hierarchical neural architectures pairing primary embedding dimensions (`embed_dims`) with internal channel mixer sub-spaces (`mixer_dims`), forward operations and layer initialization MUST mathematically enforce that:
1. `mixer_dim <= embed_dim`, 
2. `embed_dim % mixer_dim == 0` (or `mixer_dim` is an exact divisor of multi-head group allocations), and
3. Tensor rank and stride alignments are asserted at block construction time.

**WHY**:
Failure to enforce strict divisibility or dimension boundaries causes runtime `RuntimeError: shape invalid for input of size` during dynamic spatial downsampling, breaks tensor core memory alignments (requiring sub-optimal memory padding during mixed-precision FP16/BF16 matrix multiplication), and causes silent channel-slicing artifacts where non-divisible features are truncated.

**WHEN TO APPLY**:
Any token-mixer, self-attention, channel-mixing, or MLP bottleneck layer within custom vision backbone blocks or multi-scale architectures.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn

class VisionHOPEMixerBlock(nn.Module):
    def __init__(self, embed_dim: int, mixer_dim: int, spatial_tokens: int) -> None:
        super().__init__()
        # Invariant 1: Mixer bottleneck constraint
        if mixer_dim > embed_dim:
            raise ValueError(
                f"Mixer dimension ({mixer_dim}) cannot exceed embedding dimension ({embed_dim})"
            )
        
        # Invariant 2: Hardware-friendly alignment invariant
        if embed_dim % mixer_dim != 0:
            raise ValueError(
                f"Embedding dimension ({embed_dim}) must be cleanly divisible by mixer dimension ({mixer_dim})"
            )

        self.embed_dim = embed_dim
        self.mixer_dim = mixer_dim
        self.spatial_tokens = spatial_tokens

        # Compression & expansion projections
        self.compress = nn.Linear(embed_dim, mixer_dim, bias=False)
        self.mixer_act = nn.GELU()
        self.expand = nn.Linear(mixer_dim, embed_dim, bias=False)
        self.norm = nn.LayerNorm(embed_dim)

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        # Expected input shape: [B, N, C] where C == embed_dim
        B, N, C = x.shape
        if C != self.embed_dim:
            raise RuntimeError(
                f"Channel dimension mismatch: Expected {self.embed_dim}, encountered {C}"
            )

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T16:09:44.034Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797178184034",
    "title": "Dimensionally Locked Mixer Projection Invariants",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-psrben-visionhope-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "f01f2bfdf440de6dba69217cd068bfded11a52a1d7901a4ef9062502c4fd2393"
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
        "Harvested/verified timestamp recorded: 2026-12-13T16:09:44.034Z"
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
  "auth_token": "91f2293743a2a5c2d87b968fa683250d1e5f952ccf3321fe9edb6ee5bca18e2e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
