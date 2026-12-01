# Candidate Directive: [CD-P5EV] Enforce CLS Extraction Over Mean Pooling in Asymmetric Bi-Encoders

<!-- PROVENANCE_START
{
  "source_repository": "hf-baai-bge-small-en-v1.5-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-01T11:43:36.720Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-baai-bge-small-en-v1.5-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-baai-bge-small-en-v1.5-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-01T11:43:36.720Z`  
> **Learning ID**: `LEARN-EVO-hf-baai-bge-small-en-v1.5-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When serving or embedding with BGE v1.5 models, inference pipelines MUST extract the first token vector (`last_hidden_state[:, 0, :]`) and MUST NOT apply attention-mask-weighted mean pooling across the sequence dimension, followed by mandatory $L_2$ vector normalization.

**WHY**:
BGE v1.5 was trained via contrastive multi-stage pre-training where the classification token `[CLS]` aggregates cross-attention sequence information into a single vector. Applying mean pooling distorts the learned semantic projection, dropping MTEB retrieval NDCG@10 scores by over 18% and degrading clustering V-measure metrics. Furthermore, omitting $L_2$ normalization renders inner-product index scoring mathematically invalid.

**WHEN TO APPLY**:
Applies to all inference engines, ONNX runtimes, TensorRT plugins, C++ LibTorch serving harnesses, and Python microservices integrating BGE v1.0/v1.5 bi-encoders.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn.functional as F
from transformers import AutoTokenizer, AutoModel

class BGEEncoder:
    def __init__(self, model_name_or_path: str, device: str = "cuda"):
        self.tokenizer = AutoTokenizer.from_pretrained(model_name_or_path)
        self.model = AutoModel.from_pretrained(model_name_or_path).to(device)
        self.model.eval()
        self.device = device
        self.query_instruction = "Represent this sentence for searching relevant passages: "

    @torch.inference_mode()
    def encode_queries(self, queries: list[str]) -> torch.Tensor:
        prefixed = [self.query_instruction + q for q in queries]
        return self._forward(prefixed)

    @torch.inference_mode()
    def encode_corpus(self, passages: list[str]) -> torch.Tensor:
        return self._forward(passages)

    def _forward(self, texts: list[str]) -> torch.Tensor:
        inputs = self.tokenizer(
            texts,
            padding=True,
            truncation=True,
            max_length=512,
            return_tensors="pt"
        ).to(self.device)
        
        outputs = self.model(**inputs)
        # BGE v1.5 invariant: CLS token pooling (Index 0)
        cls_embeddings = outputs.last_hidden_state[:, 0, :]
        # Mandatory L2 normalization: v / max(||v||_2, eps)
        norm_embeddings = F.normalize(cls_embeddings, p=2, dim=1, eps=1e-12)
        return norm_embeddings
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-01T11:43:36.867Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796125416867",
    "title": "Enforce CLS Extraction Over Mean Pooling in Asymmetric Bi-Encoders",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-baai-bge-small-en-v1.5-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "4ec0e082c0f7d6d131b56e63296c7ace1e22f5ddf72d97c404d6e64990f196ed"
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
        "Harvested/verified timestamp recorded: 2026-12-01T11:43:36.868Z"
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
  "auth_token": "b220ce9352650f31a819ff6ddf5d910e75be7fe898e4c39a883066a2389bc150"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
