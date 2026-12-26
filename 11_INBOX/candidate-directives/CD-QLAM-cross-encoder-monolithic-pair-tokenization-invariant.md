# Candidate Directive: [CD-QLAM] Cross-Encoder Monolithic Pair Tokenization Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-cross-encoder-ms-marco-minilm-l6-v2-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-26T09:24:32.016Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-cross-encoder-ms-marco-minilm-l6-v2-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-cross-encoder-ms-marco-minilm-l6-v2-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-26T09:24:32.016Z`  
> **Learning ID**: `LEARN-EVO-hf-cross-encoder-ms-marco-minilm-l6-v2-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When feeding sequence pairs into a Cross-Encoder for ranking or classification, runtime tokenizers MUST receive the pair as distinct arguments `tokenizer(text_a, text_b)` or as tuples `(text_a, text_b)` to the batch encoder. Tokenizers MUST NEVER receive pre-concatenated strings (e.g., `f"{query} {passage}"`) without explicit token-type segment delineation, and `truncation='only_second'` MUST be explicitly enforced to prevent silent truncation of the query.

**WHY**:
Pre-concatenating strings with whitespace causes `BertTokenizer` to assign `token_type_ids = 0` to all tokens and inserts only a single `[SEP]` token at the very end. The BERT transformer architecture relies on the dual-segment embedding layer:
$$\mathbf{E}_{input} = \mathbf{E}_{tok} + \mathbf{E}_{pos} + \mathbf{E}_{seg}$$
Without `token_type_ids = 1` on the passage tokens, cross-attention fails to differentiate query context from document context, degrading retrieval precision (NDCG@10 collapses). Furthermore, default symmetric truncation (`truncation=True`) cuts tokens evenly from both ends or from the longest sequence, which can silently truncate crucial search keywords in long queries when paired with massive passages.

**WHEN TO APPLY**:
Any transformer cross-encoder, sequence-pair classifier, natural language inference (NLI) model, or extractive question-answering system using BERT/RoBERTa/DeBERTa backbones.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import List, Tuple
import torch
from transformers import AutoTokenizer, AutoModelForSequenceClassification

class CrossEncoderRanker:
    def __init__(self, model_name: str, max_length: int = 512):
        self.tokenizer = AutoTokenizer.from_pretrained(model_name)
        self.model = AutoModelForSequenceClassification.from_pretrained(model_name)
        self.model.eval()
        self.max_length = max_length

    def score_pairs(self, query: str, passages: List[str], batch_size: int = 64) -> List[float]:
        all_scores: List[float] = []
        
        # Guard against empty candidate list
        if not passages:
            return all_scores

        for i in range(0, len(passages), batch_size):
            batch_passages = passages[i:i + batch_size]
            queries = [query] * len(batch_passages)
            
            # Explicit pair tokenization with asymmetrical truncation
            encoded = self.tokenizer(
                text=queries,
                text_pair=batch_passages,
                padding=True,
                truncation='only_second',  # PRESERVE QUERY IN ENTIRETY
                max_length=self.max_length,
                return_tensors="pt"
            )
            
            # Invariant assertion on segment IDs
            assert "token_type_ids" in encoded, "Cross-encoder requires segment/token_type_ids"
            assert (encoded["token_type_ids"] == 1).any(), "Segment 1 must exist for passage tokens"

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-26T09:24:32.203Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798277072202",
    "title": "Cross-Encoder Monolithic Pair Tokenization Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-cross-encoder-ms-marco-minilm-l6-v2-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "181cb95029874d72cb57f0992acd88a4e805f93c218bc6cbe48bda705cf7a67e"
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
        "Harvested/verified timestamp recorded: 2026-12-26T09:24:32.203Z"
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
  "auth_token": "693161673b321c61fe44fc7651545491b6a97026861c09f782d106e14196284e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
