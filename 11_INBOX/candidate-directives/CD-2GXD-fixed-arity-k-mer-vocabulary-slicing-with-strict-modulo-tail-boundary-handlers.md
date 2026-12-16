# Candidate Directive: [CD-2GXD] Fixed-Arity K-mer Vocabulary Slicing with Strict Modulo-Tail Boundary Handlers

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
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When expanding a token vocabulary to represent discrete biological, chemical, or structured byte sequences using fixed-width chunking ($k$-mers), the tokenizer MUST implement an exact residual tail resolution scheme ($L \bmod k$) using dedicated partial tokens or deterministic padding markers. The tokenizer MUST NOT drop residual suffixes, silently pad with zero-bytes, or fall back to arbitrary sub-word BPE character fragmentation.

**WHY**:
Genomic sequences carry frame-sensitive information. If a sequence of length $47$ is chunked into $6$-mers ($7 \times 6 = 42$), $5$ residual nucleotides remain. Dropping these $5$ bases alters reading frames and invalidates variant prediction tasks. Allowing an underlying character-level BPE fallback creates severe distribution shift: the model receives $6$-mer tokens for upstream sequence and single-character BPE tokens for suffixes, destroying structural attention patterns. Allocating exactly $\sum_{i=1}^{k-1} 4^i$ ($4^1 + 4^2 + 4^3 + 4^4 + 4^5 = 4 + 16 + 64 + 256 + 1024 = 1{,}364$) tail tokens ensures closed-form invariant representation of any arbitrary-length DNA string.

**WHEN TO APPLY**:
Any domain tokenizer operating on fixed base alphabets (Genomics, Proteomics, Hex-encoded binary dumps, SMILES strings) where length is arbitrary and chunking size $k > 1$.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import List, Tuple

class KmerSequenceTokenizer:
    """
    Closed-form K-mer tokenizer supporting exact modulo-tail residual encoding.
    Ensures zero character loss and preserves canonical sequence frame boundaries.
    """
    def __init__(self, k: int = 6):
        self.k = k
        self.bases = ["A", "C", "G", "T"]
        self.dna_start_token = "<dna>"
        self.dna_end_token = "</dna>"
        self.oov_token = "<oov>"
        
        # Build 6-mer canonical vocabulary: 4^6 = 4096 entries
        self.canonical_kmers = {}
        idx = 0
        self._build_kmers("", self.k, self.canonical_kmers)
        
        # Build tail tokens for lengths 1 to k-1: 4 + 16 + 64 + 256 + 1024 = 1364 entries
        self.tail_tokens = {}
        for tail_len in range(1, self.k):
            self._build_kmers("", tail_len, self.tail_tokens)
            
        # Total specialized tokens = 4096 (canonical) + 1364 (tails) + 3 (control) = 5463
        assert len(self.canonical_kmers) == 4096
        assert len(self.tail_tokens) == 1364

    def _build_kmers(self, prefix: str, depth: int, target_dict: dict) -> None:
        if depth == 0:
            target_dict[prefix] = len(target_dict)
            return
        for b in self.bases:
            self._build_kmers(prefix + b, depth - 1, target_dict)

    def tokenize_dna(self, sequence: str) -> List[str]:
        seq_clean = sequence.strip().upper()
        tokens = [self.dna_start_token]

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T12:05:01.871Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797422701871",
    "title": "Fixed-Arity K-mer Vocabulary Slicing with Strict Modulo-Tail Boundary Handlers",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-huggingfacebio-carbon-x-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "1c7ca89d171751c40e092229dffa3d76a3d07806d49e15c8f50cedf0f094aa54"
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
        "Expresses generalized engineering invariants (4 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-16T12:05:01.872Z"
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
  "auth_token": "7a49912411f5d440959b066929d293f0e6f88d986028a6eacd7459428dd5222b"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
