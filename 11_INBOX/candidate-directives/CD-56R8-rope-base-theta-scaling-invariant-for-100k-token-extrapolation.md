# Candidate Directive: [CD-56R8] RoPE Base-Theta Scaling Invariant for 100k+ Token Extrapolation

<!-- PROVENANCE_START
{
  "source_repository": "hf-liquidai-lfm2.5-24b-a2b-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-20T04:17:55.851Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-liquidai-lfm2.5-24b-a2b-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-liquidai-lfm2.5-24b-a2b-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-20T04:17:55.851Z`  
> **Learning ID**: `LEARN-EVO-hf-liquidai-lfm2.5-24b-a2b-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When scaling model context windows to $\ge 131,072$ tokens without linear/dynamic NTK interpolation scaling factors, the base frequency constant $\Theta$ (`rope_theta`) MUST be scaled upward by at least three orders of magnitude from standard defaults (e.g., from standard $\Theta=10^4$ to $\Theta \ge 1.0 \times 10^7$).

Any runtime loading model configs with `max_position_embeddings >= 131072` MUST reject or trigger a hard invariant check if `rope_theta < 1000000.0`, preventing high-dimensional rotary position phase wrap-around.

**WHY**:
In RoPE (Rotary Position Embeddings), the angle for dimension index $2i$ at position $m$ is given by:
$$\theta_i = m \cdot b^{-2i/d}, \quad b = \text{rope\_theta}$$
For hidden head dimension $d=64$ and token position $m = 131,072$:
If standard $b = 10,000$ is used, the lowest frequency component ($i = d/2 - 1 = 31$) yields:
$$\theta_{31} = 131,072 \cdot 10,000^{-62/64} \approx 131,072 \cdot 1.34 \times 10^{-4} \approx 17.56 \text{ radians} \approx 2.8 \times 2\pi$$
The position vector cycles through almost 3 complete revolutions even at the slowest frequency band. When $b = 10,000,000$ ($10^7$):
$$\theta_{31} = 131,072 \cdot (10^7)^{-62/64} \approx 131,072 \cdot 1.48 \times 10^{-7} \approx 0.0194 \text{ radians} \ll 2\pi$$
Scaling $\Theta = 10^7$ ensures that all dimension frequencies remain strictly monotonic and non-periodic over the entire $131,072$ context length, completely eliminating rotational phase collisions where tokens separated by tens of thousands of positions produce identical positional dot products.

**WHEN TO APPLY**:
Any attention implementation handling long-context causal models ($>32\text{k}$ tokens) operating under standard RoPE parameters.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch

class RoPEEmbedding(torch.nn.Module):
    def __init__(self, dim: int, max_position_embeddings: int = 131072, rope_theta: float = 10000000.0):
        super().__init__()
        assert rope_theta >= 1e6 or max_position_embeddings <= 32768, (
            f"Config violation: rope_theta ({rope_theta}) is dangerously low "
            f"for context length {max_position_embeddings}. Risk of rotational collision."
        )
        self.dim = dim
        self.max_position_embeddings = max_position_embeddings
        self.rope_theta = rope_theta
        
        # Calculate inverse frequencies
        # inv_freq: [dim // 2]
        inv_freq = 1.0 / (self.rope_theta ** (torch.arange(0, self.dim, 2).float() / self.dim))
        self.register_buffer("inv_freq", inv_freq, persistent=False)

    def forward(self, x: torch.Tensor, seq_len: int) -> Tuple[torch.Tensor, torch.Tensor]:
        t = torch.arange(seq_len, device=x.device, dtype=self.inv_freq.dtype)
        freqs = torch.outer(t, self.inv_freq) # [seq_len, dim // 2]
        emb = torch.cat((freqs, freqs), dim=-1) # [seq_len, dim]
        return emb.cos(), emb.sin()
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Defaulting rope_theta to 10000.0 on long-context models
def bad_rope_setup(dim=64, max_seq=131072):

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-20T04:17:56.084Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797740276084",
    "title": "RoPE Base-Theta Scaling Invariant for 100k+ Token Extrapolation",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-liquidai-lfm2.5-24b-a2b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "49bf55993b58215092145afc7b680c12e2f0bac2dbc5a12057aba61c1eee0bad"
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
        "Harvested/verified timestamp recorded: 2026-12-20T04:17:56.084Z"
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
  "auth_token": "e115de5411e28644cc5c71c6aa520ce1cd067421606d578fdbd597ac4bb30dc8"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
