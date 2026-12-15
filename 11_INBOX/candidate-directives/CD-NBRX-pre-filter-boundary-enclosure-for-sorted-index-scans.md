# Candidate Directive: [CD-NBRX] Pre-Filter Boundary Enclosure for Sorted Index Scans

<!-- PROVENANCE_START
{
  "source_repository": "webrecorder/pywb",
  "source_url": "https://github.com/webrecorder/pywb",
  "source_version": "c67763d2",
  "license": "GPL-3.0",
  "timestamp": "2026-12-15T10:13:36.477Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-webrecorder-pywb",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [webrecorder/pywb](https://github.com/webrecorder/pywb) (Revision: `c67763d2`).  
> **License**: GPL-3.0 | **Timestamp**: `2026-12-15T10:13:36.477Z`  
> **Learning ID**: `learn-github-webrecorder-pywb`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When evaluating queries against sorted or indexed key-value collections that apply secondary post-filters, the query executor MUST enforce an absolute physical scan boundary (`scan_limit`) at the raw iterator ingestion layer, completely independent of the client's output limit (`limit`).

**WHY**:
If post-filtering logic discards candidates downstream (e.g., matching a URL prefix that shares 5,000,000 keys but filters on an infrequent parameter), a query with `limit=10` will force the iterator to evaluate millions of disk blocks or index lines. This triggers algorithmic denial-of-service, CPU spikes, and page cache thrashing. The iteration MUST abort when `scanned == scan_limit`, regardless of whether zero filtered results have been matched.

**WHEN TO APPLY**:
Apply to all search engines, database cursor adapters, log parsers, and CDX/LSM-tree index iterators where queries combine prefix ranges with post-retrieval predicates (e.g., regex filters, MIME matchers, fuzzy param checks).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import logging
from typing import Iterator, TypeVar, Optional, Any

T = TypeVar('T')
logger = logging.getLogger(__name__)

def bounded_index_scan(
    source_iter: Iterator[T],
    scan_limit: Optional[int],
    query_context: Any
) -> Iterator[T]:
    """
    Consumes at most `scan_limit` raw records from the underlying sorted source.
    Prevents unbounded disk seeks when downstream predicates reject most keys.
    """
    if scan_limit is None or scan_limit <= 0:
        yield from source_iter
        return

    for scanned, record in enumerate(source_iter):
        if scanned >= scan_limit:
            logger.warning(
                "Scan aborted at safety boundary: limit=%d, ctx=%s",
                scan_limit,
                query_context
            )
            return
        yield record
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Post-filter limit without pre-filter scan cap
def unsafe_query(index_iter, filter_fn, client_limit=100):
    matched = []
    # If filter_fn returns False for 2 million records, the loop keeps running,
    # holding the connection open and blocking worker greenlets/threads!
    for record in index_iter:
        if filter_fn(record):
            matched.append(record)
            if len(matched) >= client_limit:
                break
    return matched
```

**VERIFICATION METHOD**:
Inject a mock source containing $N$ records ($N = 100,000$) where zero items satisfy the post-filter condition. Execute a query with `scan_limit = 50`. Assert via spy/mock that the source iterator advances exactly $50 + 1$ times and returns an empty set in $<5\text{ ms}$.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-15T10:13:36.475Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797329616475",
    "title": "Pre-Filter Boundary Enclosure for Sorted Index Scans",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "webrecorder/pywb",
    "source_uri": "https://github.com/webrecorder/pywb",
    "source_version": "HEAD",
    "content_hash": "805c9305d1abe2ee0d5aae9b9073edd6ac0a841328dc7a58cb9fa339ede29210"
  },
  "evidence_fingerprint": "5c7fbcc97293e38f",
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
        "Direct empirical evidence ratio: 0% (0/5)",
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
        "Harvested/verified timestamp recorded: 2026-12-15T10:13:36.475Z"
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
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "551c3f8ddc1b0cd788e76c63e06dd221aeb406cb4179e29260a1632cf7fe9691"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
