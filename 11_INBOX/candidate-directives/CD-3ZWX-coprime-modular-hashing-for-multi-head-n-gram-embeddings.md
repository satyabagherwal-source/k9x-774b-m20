# Candidate Directive: [CD-3ZWX] Coprime Modular Hashing for Multi-Head N-gram Embeddings

<!-- PROVENANCE_START
{
  "source_repository": "hf-tencent-hy4.1-flash-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-24T11:23:35.494Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-tencent-hy4.1-flash-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-tencent-hy4.1-flash-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-24T11:23:35.494Z`  
> **Learning ID**: `LEARN-EVO-hf-tencent-hy4.1-flash-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
Multi-head hash-bucket embedding lookups over composite textual inputs (e.g., $n$-grams) MUST assign distinct, verifiable prime numbers to each embedding head's bucket modulo across every layer. Hashing schemes MUST NOT use powers-of-two modulo arithmetic or identical modulo bases across parallel attention heads.

**WHY**:
Power-of-two modulo masking (`hash & (2^N - 1)`) causes extreme harmonic collisions for natural language tokens exhibiting regular morphological or byte-pair tokenization intervals. If parallel projection heads share identical bucket spaces, multi-head capacity degenerates because distinct heads collapse to identical feature collision patterns. Prime bucket sizes ensure uniform distribution across hash slots and head orthogonality.

**WHEN TO APPLY**:
Any token embedding layer or caching table utilizing learned continuous representations for variable-length $n$-gram sequences without expanding sequence lengths or vocabulary token indices.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
from typing import List

class MultiHeadEngramEmbedding(nn.Module):
    def __init__(self, layer_id: int, head_vocab_primes: List[int], embed_dim: int):
        super().__init__()
        self.num_heads = len(head_vocab_primes)
        self.embed_dim = embed_dim
        # Register primes as persistent non-trainable buffers
        for i, prime in enumerate(head_vocab_primes):
            assert self._is_prime(prime), f"Vocabulary size {prime} must be prime!"
            self.register_buffer(f"prime_mod_{i}", torch.tensor(prime, dtype=torch.int64))
            
        self.tables = nn.ModuleList([
            nn.Embedding(prime, embed_dim) for prime in head_vocab_primes
        ])

    @staticmethod
    def _is_prime(n: int) -> bool:
        if n <= 1: return False
        if n <= 3: return True
        if n % 2 == 0 or n % 3 == 0: return False
        i = 5
        while i * i <= n:
            if n % i == 0 or n % (i + 2) == 0: return False
            i += 6
        return True

    def forward(self, ngram_hash_codes: torch.Tensor) -> torch.Tensor:
        """
        ngram_hash_codes: Tensor of shape [batch_size, seq_len] with uint64/int64 pre-hashes
        Returns: [batch_size, seq_len, num_heads * embed_dim]
        """
        head_outputs = []
        for i, emb in enumerate(self.tables):
            prime = getattr(self, f"prime_mod_{i}")
            # Non-negative modulo reduction

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-24T11:23:35.696Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798111415696",
    "title": "Coprime Modular Hashing for Multi-Head N-gram Embeddings",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-tencent-hy4.1-flash-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "fd8dc0c2ccb8afac76dc56ebfb799a50fdb97dfd585e412a444605cd6ae57a5c"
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
        "Harvested/verified timestamp recorded: 2026-12-24T11:23:35.696Z"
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
  "auth_token": "d07a5f3c7e05331f5283d102fd01a77a2b7cbddf7c2f98bf3caf3583e58df484"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
