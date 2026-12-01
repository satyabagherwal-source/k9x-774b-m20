# Candidate Directive: [CD-P5EW] Isolate Asymmetric Query-Passage Prefix Contamination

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
In dense asymmetric retrieval pipelines, systems MUST decouple query vector construction from corpus document ingestion. System interfaces MUST NOT accept document inputs through paths that prepend query retrieval prompts.

**WHY**:
BGE models utilize asymmetric optimization where queries and documents occupy distinct sub-manifolds within the unit sphere. Prepending `"Represent this sentence for searching relevant passages: "` to corpus passages forces documents into the query representation distribution. This induces synthetic semantic drift, causes cross-passage false matches in dense indices, and degrades ArguAna / HotpotQA NDCG@10 by up to 24%.

**WHEN TO APPLY**:
Any ingestion pipeline feeding vector stores (e.g., Milvus, Qdrant, Pinecone, FAISS, OpenSearch) and all RAG query execution handlers.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from enum import Enum
from pydantic import BaseModel, Field

class IngestionType(str, Enum):
    QUERY = "query"
    DOCUMENT = "document"

class TextPayload(BaseModel):
    text: str = Field(..., min_length=1)
    kind: IngestionType

class StrictPrefixTransformer:
    BGE_QUERY_PREFIX = "Represent this sentence for searching relevant passages: "

    @classmethod
    def prepare_input(cls, payload: TextPayload) -> str:
        if payload.kind == IngestionType.QUERY:
            # Strictly prepend query prompt
            return f"{cls.BGE_QUERY_PREFIX}{payload.text.strip()}"
        elif payload.kind == IngestionType.DOCUMENT:
            # Strictly preserve passage text without prefix
            return payload.text.strip()
        raise ValueError(f"Unsupported IngestionType: {payload.kind}")
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Unified encoding method assuming identical pipeline for queries and corpus
def embed_generic(texts: list[str], is_query: bool = False):
    # VIOLATION: Accidental default bleeding or global prefixing
    prefix = "Represent this sentence for searching relevant passages: "
    # If developer forgets to set is_query=False or defaults to True,
    # the entire database corpus is poisoned with query instructions!
    return model.encode([f"{prefix}{t}" for t in texts])
```

**VERIFICATION METHOD**:
Unit testing via automated invariant assertions preventing document text mutation:

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-01T11:43:36.871Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796125416871",
    "title": "Isolate Asymmetric Query-Passage Prefix Contamination",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-baai-bge-small-en-v1.5-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "f7484c326cf3e14035854db3f31f9ea9054da22cd8db1cfb118279d70d3062bc"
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
        "Harvested/verified timestamp recorded: 2026-12-01T11:43:36.871Z"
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
  "auth_token": "cf2ecc2794baf04d7dcee6fa782d823baa82730d965d7781fac0d625758a16fe"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
