# Candidate Directive: [CD-3HR6] Context-Grounded Candidate Shortlisting Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-supersoniclabs-julia-1-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T09:13:29.072Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-supersoniclabs-julia-1-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-supersoniclabs-julia-1-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T09:13:29.072Z`  
> **Learning ID**: `LEARN-EVO-hf-supersoniclabs-julia-1-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When utilizing sub-billion parameter decision models (e.g., $\le 200\text{M}$ parameters) for large candidate spaces ($|\mathcal{C}| > 16$), the architecture MUST NOT evaluate all candidates in a single flat classification pass. The pipeline MUST execute a two-stage hierarchical funnel: an initial dense bi-encoder or lexical shortlist retrieval stage ($K \le 16$), followed by the joint discriminator cross-scoring pass.

**WHY**:
At 144.3M parameters, attention capacity and positional resolution degrade non-linearly when processing wide candidate lists simultaneously. In benchmarks, Julia-1 achieved 94% on AG News (4 labels) and 86% on DAIR Emotion (6 labels), but dropped to 64% on Banking77 when evaluating 72 candidates directly. Forcing small models to arbitrate over wide candidate pools causes logit dispersion, cross-attention dilution, and severe recency/primacy bias across option tokens.

**WHEN TO APPLY**:
Apply in any agent routing, intent classification, or tool-selection subsystem where candidate action counts exceed 16 items and total model parameters are under 1B.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
"""
Hierarchical Candidate Shortlisting and Decision Pipeline.
Enforces K <= 16 candidate constraint before joint scoring.
"""
from typing import List, Dict, Any, Tuple
import numpy as np
import torch
import torch.nn.functional as F

class HierarchicalDecisionRouter:
    MAX_JOINT_CANDIDATES: int = 16

    def __init__(self, shortlist_encoder, decision_model, decision_tokenizer):
        self.shortlist_encoder = shortlist_encoder
        self.decision_model = decision_model
        self.tokenizer = decision_tokenizer

    @torch.inference_mode()
    def route_decision(
        self,
        state: str,
        question: str,
        candidates: List[str]
    ) -> Dict[str, Any]:
        if not candidates:
            raise ValueError("Candidate set must be non-empty.")
            
        # Fast-path: Direct execution if within capacity
        if len(candidates) <= self.MAX_JOINT_CANDIDATES:
            return self._score_candidates(state, question, candidates)

        # Stage 1: Coarse retrieval / Shortlisting (Bi-Encoder Dot-Product)
        query_text = f"Context: {state}\nQuery: {question}"
        query_vec = self.shortlist_encoder.encode(query_text, normalize_embeddings=True)
        cand_vecs = self.shortlist_encoder.encode(candidates, normalize_embeddings=True)
        
        sim_scores = np.dot(cand_vecs, query_vec)
        top_k_indices = np.argsort(sim_scores)[::-1][:self.MAX_JOINT_CANDIDATES]

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T09:13:29.244Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796462009244",
    "title": "Context-Grounded Candidate Shortlisting Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-supersoniclabs-julia-1-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "06674daa3498e8d2d6b5652e3da3b36771e21993e5e81ff107f5498ae2772cb7"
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
        "Harvested/verified timestamp recorded: 2026-12-05T09:13:29.245Z"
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
  "auth_token": "554864084cc086f9f1ec56446040074166665e998aa40901bc4092fa6133f4af"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
