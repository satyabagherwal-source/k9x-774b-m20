# Candidate Directive: [CD-STM7] Two-Stage Retrieval Over-Fetch and Lexical Reranking Invariant

<!-- PROVENANCE_START
{
  "source_repository": "oracle-devrel/oracle-ai-developer-hub",
  "source_url": "https://github.com/oracle-devrel/oracle-ai-developer-hub",
  "source_version": "5ea8ccdc",
  "license": "PERMISSIVE_OPEN_SOURCE",
  "timestamp": "2026-12-09T08:15:53.071Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-oracle-devrel-oracle-ai-developer-hub",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [oracle-devrel/oracle-ai-developer-hub](https://github.com/oracle-devrel/oracle-ai-developer-hub) (Revision: `5ea8ccdc`).  
> **License**: PERMISSIVE_OPEN_SOURCE | **Timestamp**: `2026-12-09T08:15:53.071Z`  
> **Learning ID**: `learn-github-oracle-devrel-oracle-ai-developer-hub`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When building hybrid vector-lexical search pipelines or post-retrieval deduplication filters over embedding indices, the system **MUST NOT** fetch only the target count $k$ from the vector store. The system **MUST** query an over-fetched pool of candidates $k_{\text{fetch}} = \min(\max(k \cdot 5, 50), 200)$, perform composite semantic deduplication and entity exclusion on the over-fetched pool, calculate normalized lexical rank scores using TF-IDF or BM25, compute a bounded composite score ($S = \alpha \cdot S_{\text{vector}} + \beta \cdot S_{\text{lexical}}$), and slice to $k$ only at the terminal exit boundary.

**WHY**:
Pure vector search suffers from semantic drift, high recall of identical catalog clones (duplicates with distinct IDs), and exclusion truncation. If an exclusion filter (e.g., omitting the currently viewed product) or a deduplication filter is applied *after* retrieving exactly $k$ items, the final result set shrinks below $k$, starving the consumer UI. Furthermore, pure dense embeddings fail on exact keyword or sku matches; without an over-fetched candidate pool re-scored via lexical analysis, keyword precision drops significantly.

**WHEN TO APPLY**:
Any RAG search, recommendation engine, or e-commerce catalog retrieval layer integrating vector databases (Oracle Vector DB, pgvector, Pinecone, Milvus) with client-side attribute filtering and reranking.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import Any, Dict, List, Optional, Set, Tuple
from pydantic import BaseModel
from sklearn.feature_extraction.text import TfidfVectorizer


class SearchResult(BaseModel):
    id: str
    score: float
    ranking_score: Optional[float] = None
    title: str
    description: str
    category: str
    price: float


def query_hybrid_bounded(
    client: Any,
    query_vector: List[float],
    top_k: int,
    min_price: float,
    max_price: float,
    excluded_id: Optional[str] = None,
    rerank_text: Optional[str] = None,
) -> List[SearchResult]:
    # Invariant: Calculate over-fetch envelope to prevent post-filter starvation
    fetch_k = 200 if rerank_text else min(max(top_k * 5, 50), 200)

    raw_matches = client.query_vectors(vector=query_vector, limit=fetch_k)
    results = [SearchResult(**m) for m in raw_matches]

    bounded: List[SearchResult] = []
    seen_entities: Set[Tuple[str, str, str, float]] = set()

    def entity_key(item: SearchResult) -> Tuple[str, str, str, float]:
        # Casefold and collapse arbitrary whitespace sequences
        norm_title = " ".join(item.title.casefold().split())
        norm_desc = " ".join(item.description.casefold().split())
        norm_cat = " ".join(item.category.casefold().split())
        return (norm_title, norm_desc, norm_cat, item.price)

    for item in results:
        if not (min_price <= item.price <= max_price):
            continue
        if excluded_id and item.id == excluded_id:
            continue

        key = entity_key(item)
        if key in seen_entities:
            continue
        seen_entities.add(key)
        bounded.append(item)

        if not rerank_text and len(bounded) >= top_k:
            break

    if rerank_text and bounded:
        # Lexical fusion: Double weight on title by token prepending
        corpus = [f"{item.title} {item.title} {item.description}" for item in bounded]
        try:
            vectorizer = TfidfVectorizer(stop_words="english", ngram_range=(1, 2), sublinear_tf=True)
            matrix = vectorizer.fit_transform(corpus + [rerank_text])
            lexical_scores = (matrix[:-1] @ matrix[-1].T).toarray().ravel()

            if any(score > 0 for score in lexical_scores):
                bounded = [
                    item.model_copy(
                        update={"ranking_score": round(0.6 * item.score + 0.4 * float(lex), 4)}
                    )
                    for item, lex in zip(bounded, lexical_scores)
                ]
                bounded.sort(key=lambda x: x.ranking_score or 0.0, reverse=True)
        except ValueError:
            # Vectorizer vocabulary empty (e.g., query contains only stop words)
            pass

    return bounded[:top_k]
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Direct k retrieval followed by post-filtering and no lexical fusion.
# Results in empty or underpopulated UI if matches match exclusion or deduplication filters.
def query_vector_buggy(client, query_vector, top_k, excluded_id):
    results = client.query_vectors(vector=query_vector, limit=top_k)  # STARVATION RISK!
    filtered = [r for r in results if r["id"] != excluded_id]
    return filtered  # Returns < top_k items to the caller
```

**VERIFICATION METHOD**:
Property-based unit test generating 20 mock vector returns where 10 items share identical normalized entity keys and 1 item matches `excluded_id`. Assert that calling `query_hybrid_bounded(..., top_k=10)` returns exactly 10 distinct non-excluded results when sufficient candidates exist in the vector index.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T08:15:53.069Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796804153069",
    "title": "Two-Stage Retrieval Over-Fetch and Lexical Reranking Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "oracle-devrel/oracle-ai-developer-hub",
    "source_uri": "https://github.com/oracle-devrel/oracle-ai-developer-hub",
    "source_version": "HEAD",
    "content_hash": "0af93874f662bc3470708acc4affeca2b66dfc378ec246f39946f80422b2b013"
  },
  "evidence_fingerprint": "ece9d10e7392fc66",
  "dimensions": {
    "source_reliability": {
      "status": "PASS",
      "score": 0.6,
      "tier": "TIER_3_COMMUNITY_OPEN",
      "findings": [],
      "details": [
        "Source originates from community open repository",
        "Source version unpinned (HEAD), subject to upstream drift",
        "Cryptographic SHA-256 payload integrity hash present"
      ]
    },
    "evidence_quality": {
      "status": "FAIL",
      "score": 0,
      "corroboration_tier": "INDEPENDENCE_UNVERIFIED",
      "effective_sources": 0,
      "direct_evidence_ratio": 0,
      "findings": [],
      "details": [
        "Direct empirical evidence ratio: 0% (0/1)",
        "Evidence-to-claim lexical alignment: 0%"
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
        "Harvested/verified timestamp recorded: 2026-12-09T08:15:53.069Z"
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
    "Empirical evidence records"
  ],
  "limitations": [
    "Staleness risk: MEDIUM"
  ],
  "evidence_references": [
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "69089f1cb1aea7d1372bdd3ce7ebd9b576686c12975144920603acbf38ffe209"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
