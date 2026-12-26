# Candidate Directive: [CD-QLAN] Regression Reranker Uncalibrated Logit Preservation Invariant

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
Downstream ranking pipelines consuming models with `sbert_ce_default_activation_function: "torch.nn.modules.linear.Identity"` MUST sort candidate items using raw logits without applying `torch.sigmoid()` or `torch.softmax()`, unless downstream systems strictly require calibrated probabilities, in which case a calibrated temperature or isotonic regression layer MUST be empirically fitted. Downstream code MUST NOT pass multiple pairs into a softmax across the pair dimension.

**WHY**:
`ms-marco-MiniLM-L6-v2` is trained as a single-output point-wise cross-entropy/margin-MSE reranker outputting an unbounded scalar $s \in (-\infty, +\infty)$ from `num_labels = 1`. 
1. Applying `Softmax` across the candidate list causes dynamic range compression where scores become relative to the batch composition rather than document relevance.
2. Applying `Sigmoid` squashes extreme scores (e.g., scores > 5 or < -5) into saturating gradients near 1.0 or 0.0, destroying fine-grained margin distinctions between top-ranked documents.
3. Treating a single output logit as a binary classification logit without checking the configuration leads to evaluating `softmax(logits, dim=-1)` which crashes or returns trivially `[1.0]`.

**WHEN TO APPLY**:
All sentence-transformers `CrossEncoder` inference services, reranking microservices, and search aggregation pipelines.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import List, Dict, Any
import numpy as np

def rank_candidates(
    query: str,
    candidates: List[Dict[str, Any]],
    raw_scores: List[float]
) -> List[Dict[str, Any]]:
    """
    Ranks candidates strictly using monotonic sorting of raw identity logits.
    Does NOT squash with sigmoid or normalize with softmax.
    """
    assert len(candidates) == len(raw_scores), "Mismatched candidate and score lengths"
    
    # Attach raw unbounded score
    for cand, score in zip(candidates, raw_scores):
        cand["rerank_score"] = float(score)
        
    # Invariant: Sort descending by raw logit
    ranked = sorted(candidates, key=lambda x: x["rerank_score"], reverse=True)
    
    # Assign deterministic 1-based ranks
    for rank_idx, item in enumerate(ranked, start=1):
        item["rank"] = rank_idx
        
    return ranked
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Forcing softmax or sigmoid on single-output cross-encoder logits
outputs = model(**encoded)
logits = outputs.logits # Shape: (batch_size, 1)

# FATAL MISTAKE 1: Softmax over dim=-1 produces 1.0 for all candidates!

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-26T09:24:32.207Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798277072207",
    "title": "Regression Reranker Uncalibrated Logit Preservation Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-cross-encoder-ms-marco-minilm-l6-v2-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "ca49979836b5cea755fd615c028d41c63b928c1e4a3c200775537426a2145560"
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
        "Harvested/verified timestamp recorded: 2026-12-26T09:24:32.207Z"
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
  "auth_token": "e464b0667a4dcb9b60f1e3cba447ba5477ae2e335bd7ee39c4daa4651172ac07"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
