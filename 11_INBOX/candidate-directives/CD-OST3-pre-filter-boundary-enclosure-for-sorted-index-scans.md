# Candidate Directive: [CD-OST3] Pre-Filter Boundary Enclosure for Sorted Index Scans

<!-- PROVENANCE_START
{
  "source_repository": "webrecorder-pywb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-15T10:14:45.051Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-webrecorder-pywb-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [webrecorder-pywb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-15T10:14:45.051Z`  
> **Learning ID**: `LEARN-EVO-webrecorder-pywb-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-15T10:14:45.204Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797329685203",
    "title": "Pre-Filter Boundary Enclosure for Sorted Index Scans",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "webrecorder-pywb-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "343b9882a5832c2d919af1c7f7c808a1b61f65ec173ec7fc9e7c60859612d398"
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
        "Harvested/verified timestamp recorded: 2026-12-15T10:14:45.204Z"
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
  "auth_token": "e3e1ffcf9a759051e50b3414b46d4d89010382016f449a5ebe4534b410fea46f"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
