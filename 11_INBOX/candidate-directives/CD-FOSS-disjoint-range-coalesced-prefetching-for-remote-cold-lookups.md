# Candidate Directive: [CD-FOSS] Disjoint Range-Coalesced Prefetching for Remote Cold Lookups

<!-- PROVENANCE_START
{
  "source_repository": "starrocks-starrocks-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-19T09:18:21.605Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-starrocks-starrocks-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [starrocks-starrocks-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-19T09:18:21.605Z`  
> **Learning ID**: `LEARN-EVO-starrocks-starrocks-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When issuing read-ahead or prefetch requests for remote/cold block storage (e.g., S3, Lake storage, object stores) over a set of discrete identifiers or dictionary ordinals, the system MUST sort the ordinals, collapse adjacent or overlapping indices into continuous runs (`SparseRange`), and execute batched block fetches in ascending ordinal order.

**WHY**:
Individual random lookups against object store-backed storage incur tens to hundreds of milliseconds of HTTP handshake/roundtrip latency. Issuing un-coalesced or unordered prefetch calls saturates thread pools, causes redundant page-level cache eviction thrashing, and forces the underlying I/O layers to perform repeated small network fetches rather than single vector block reads.

**WHEN TO APPLY**:
All secondary index readers, GIN / inverted index readers, and bitmap index traversals running on remote/shared-data lake storage backends.

**VERIFIED IMPLEMENTATION PATTERN**:
```cpp
// Verified pattern from be/src/storage/index/inverted/builtin/builtin_inverted_index_iterator.cpp
void BuiltinInvertedIndexIterator::_prefetch_bitmaps(const Buffer<rowid_t>& ordinals) {
    if (ordinals.size() <= 1 || !_bitmap_itr->prefetch_enabled()) {
        return;
    }

    // 1. Sort ordinals to ensure linear SparseRange insertion
    std::vector<rowid_t> sorted(ordinals.begin(), ordinals.end());
    if (!std::is_sorted(sorted.begin(), sorted.end())) {
        std::sort(sorted.begin(), sorted.end());
    }

    // 2. Coalesce contiguous runs of ordinals into discrete Ranges
    SparseRange<> ranges;
    rowid_t begin = sorted[0];
    rowid_t end = begin + 1;
    for (size_t i = 1; i < sorted.size(); i++) {
        if (sorted[i] < end) {
            continue; // Skip duplicate ordinals
        }
        if (sorted[i] == end) {
            end++;    // Expand existing contiguous run
        } else {
            ranges.add(Range<>(begin, end));
            begin = sorted[i];
            end = begin + 1;
        }
    }
    ranges.add(Range<>(begin, end));

    // 3. Issue single coalesced batch I/O to storage engine
    _bitmap_itr->prefetch_bitmap_pages(ranges);
}
```

**NEGATIVE CONSTRAINT**:
```cpp
// ANTI-PATTERN: Issuing individual un-coalesced page reads across an unsorted collection.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T09:18:21.772Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797671901772",
    "title": "Disjoint Range-Coalesced Prefetching for Remote Cold Lookups",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "starrocks-starrocks-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "fdebf17df830f7a8512e54adc300194d390f7aa9f49b8f384b33feb794dc3302"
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
      "score": 0.8,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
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
        "Harvested/verified timestamp recorded: 2026-12-19T09:18:21.772Z"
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
  "auth_token": "9c0c66b3af1212770856caf02c6938b55e852a197ba605bf87a70589c4bb28a5"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
