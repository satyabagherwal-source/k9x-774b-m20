# Candidate Directive: [CD-6VLR] Asymmetric Compression Dynamic Range Guard (`relu_log1p`)

<!-- PROVENANCE_START
{
  "source_repository": "hf-nvidia-nvidia-nemotronlabs-re-use-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-17T00:16:17.322Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-nvidia-nvidia-nemotronlabs-re-use-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-nvidia-nvidia-nemotronlabs-re-use-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-17T00:16:17.322Z`  
> **Learning ID**: `LEARN-EVO-hf-nvidia-nvidia-nemotronlabs-re-use-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When mapping high-dynamic-range speech spectra (which can span $> 100\text{ dB}$) into neural network feature channels, speech enhancement systems MUST apply non-linear dynamic range compression prior to feature transformation using `relu_log1p` parameterized with a positive compression coefficient ($\beta \ge 1.0$), AND MUST apply the inverse transformation $f^{-1}(y) = \frac{\exp(y) - 1}{\beta}$ upon synthesis. Systems MUST NOT pass uncompressed raw power spectra or unconstrained raw decibel transformations to linear layers.

**WHY**:
Raw spectrograms possess power densities following an extreme long-tailed distribution where loud vowel formants overpower quiet consonant fricatives by orders of magnitude ($10^6:1$). Raw power spectra cause gradient explosion in early Mamba SSM projection matrices (`A_log`, `B`, `C`). Simple logarithm $\log(x)$ introduces catastrophic singular negative infinities at silent frames where magnitude approaches zero, while `log1p(relu(beta * x))` guarantees mathematical stability at $x = 0$ ($f(0) = 0$), strictly non-negative dynamic range, and continuous gradient flow.

**WHEN TO APPLY**:
All audio spectral enhancement, denoising, dereverberation, and mask-predicting neural networks.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn

class ReluLog1pCompressor(nn.Module):
    """
    Robust audio spectral compression and decompression module.
    Prevents numerical instability at silent audio frames and stabilizes gradient dynamics.
    """
    def __init__(self, beta: float = 2.0, eps: float = 1e-12):
        super().__init__()
        assert beta > 0, f"Beta parameter must be positive, got {beta}"
        self.beta = beta
        self.eps = eps

    def compress(self, mag: torch.Tensor) -> torch.Tensor:
        """
        Computes y = log(1 + relu(beta * mag))
        Guarantees y >= 0 and avoids -inf at silence.
        """
        clipped_mag = torch.clamp(mag, min=0.0)
        return torch.log1p(self.beta * clipped_mag)

    def decompress(self, comp_mag: torch.Tensor) -> torch.Tensor:
        """
        Computes inverse y = (exp(comp_mag) - 1) / beta
        Safely clamped to ensure non-negative magnitude.
        """
        decomp = torch.expm1(comp_mag) / self.beta
        return torch.clamp(decomp, min=0.0)
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Direct unbounded log without bias or clamping
def compress_broken(mag: torch.Tensor):
    # CRITICAL DEFECT: If speech contains silent segments (mag == 0.0),
    # log(0) produces -inf, polluting all backward gradients with NaNs.
    return torch.log(mag)

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T00:16:17.535Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797466577535",
    "title": "Asymmetric Compression Dynamic Range Guard (`relu_log1p`)",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-nvidia-nvidia-nemotronlabs-re-use-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "5e05f6e1d14f2eba90102d0eb14dd073d078ebf7042febd1d8ba3373f194b37d"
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
        "Harvested/verified timestamp recorded: 2026-12-17T00:16:17.535Z"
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
  "auth_token": "3447ea780c55a6c6410422708796125ac18353f6062f598f8ecb606c0eaaae89"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
