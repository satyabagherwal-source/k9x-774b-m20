# Candidate Directive: [CD-2GXE] RoPE Base Scaling for Sub-Quadratic Multi-Kilobase Attention Coherence

<!-- PROVENANCE_START
{
  "source_repository": "hf-huggingfacebio-carbon-x-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T12:05:01.695Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-huggingfacebio-carbon-x-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-huggingfacebio-carbon-x-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T12:05:01.695Z`  
> **Learning ID**: `LEARN-EVO-hf-huggingfacebio-carbon-x-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain F

## Original Learning Payload (100% Preserved)
**RULE**:
When scaling context length beyond $32{,}768$ tokens for sequential data with structural positional dependencies ($k$-mer biological sequences, long code repositories), the Rotary Position Embedding base $\theta$ (`rope_theta`) MUST be scaled to $\ge 1{,}000{,}000$, or augmented with dynamic frequency interpolation.

**WHY**:
Standard default $\theta = 10{,}000$ yields an oscillation period for the lowest frequency dimensions of $\lambda_{max} = 2\pi \cdot 10000 \approx 62{,}831$. For token positions $m \ge 30{,}000$, rotational angles wrap around or compress into dense clusters, causing catastrophic loss of long-range relative distance awareness. Scaling $\theta \to 1{,}000{,}000$ extends the wavelength of the slowest-rotating dimension to $\lambda_{max} \approx 6{,}283{,}185$, ensuring monotonic, collision-free relative positional phase encoding across context lengths up to $131{,}072$ tokens.

**WHEN TO APPLY**:
All causal transformer architectures processing sequences where token positions exceed $16\text{k}$ tokens and long-distance syntactic or biological correlations must be resolved without windowing truncation.

**VERIFIED IMPLEMENTATION PATTERN**:
```json
{
  "max_position_embeddings": 40960,
  "rope_parameters": {
    "rope_theta": 1000000,
    "rope_type": "default"
  }
}
```

```python
import torch

def compute_rope_frequencies(dim: int, seq_len: int, theta: float = 1000000.0) -> torch.Tensor:
    """
    Computes RoPE rotary frequencies with extended theta base.
    dim must be head_dim (e.g., 128).
    """
    assert dim % 2 == 0, "Head dimension must be even."
    inv_freq = 1.0 / (theta ** (torch.arange(0, dim, 2).float() / dim))
    t = torch.arange(seq_len, dtype=torch.float32)
    freqs = torch.outer(t, inv_freq)
    # Return polar rotary components (cos, sin)
    return torch.cos(freqs), torch.sin(freqs)
```

**NEGATIVE CONSTRAINT**:
```json
// ANTI-PATTERN: Attempting 40k+ context execution with default RoPE theta
{
  "max_position_embeddings": 40960,
  "rope_parameters": {
    "rope_theta": 10000.0
  }
}
// Failure: High positional degradation, attention maps diffuse into uniform entropy past 8k tokens.
```

**VERIFICATION METHOD**:

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T12:05:01.874Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797422701874",
    "title": "RoPE Base Scaling for Sub-Quadratic Multi-Kilobase Attention Coherence",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-huggingfacebio-carbon-x-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "75a6f3283a6f652325cb1620ce4ae72a188c8eea7b6d8fec2c10a3c0e6a44c4b"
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
      "score": 0.8,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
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
        "Harvested/verified timestamp recorded: 2026-12-16T12:05:01.874Z"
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
  "auth_token": "5c9baaef19d1c5fdb8bc39c3933e624d4e91f4ddbc1bae54fa7c5ca4977c4cea"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
