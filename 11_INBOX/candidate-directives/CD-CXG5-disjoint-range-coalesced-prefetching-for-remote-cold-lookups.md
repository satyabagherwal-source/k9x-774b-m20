# Candidate Directive: [CD-CXG5] Disjoint Range-Coalesced Prefetching for Remote Cold Lookups

<!-- PROVENANCE_START
{
  "source_repository": "StarRocks/starrocks",
  "source_url": "https://github.com/StarRocks/starrocks",
  "source_version": "ad8eb220",
  "license": "Apache-2.0",
  "timestamp": "2026-12-19T09:16:13.013Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-starrocks-starrocks",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [StarRocks/starrocks](https://github.com/StarRocks/starrocks) (Revision: `ad8eb220`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-19T09:16:13.013Z`  
> **Learning ID**: `learn-github-starrocks-starrocks`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
// Causes O(N) network round-trips to remote object storage instead of O(K) coalesced reads.
void BadPrefetch(const Buffer<rowid_t>& ordinals, BitmapIterator* iter) {
    for (rowid_t ord : ordinals) {
        // Synchronously or independently triggers single page reads
        iter->prefetch_single_page(ord);
    }
}
```

**VERIFICATION METHOD**:
Monitor I/O metrics using OlapReaderStatistics:
`stats->gin_predicate_dict_filtered` and network call counters. Assert that `ranges.size() <= ordinals.size()` and that the number of dispatched remote storage RPC requests matches `ranges.size()`.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T09:16:13.012Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.66,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 66%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797671773012",
    "title": "Disjoint Range-Coalesced Prefetching for Remote Cold Lookups",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "StarRocks/starrocks",
    "source_uri": "https://github.com/StarRocks/starrocks",
    "source_version": "HEAD",
    "content_hash": "fc0b434f73680b3aad53bf9e5a659d98c62307bb7218a9a1c054f05fcf347837"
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
        "Harvested/verified timestamp recorded: 2026-12-19T09:16:13.012Z"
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
  "auth_token": "82f70dea4db9089671b9326fa86607c125f67ddce2871b2f45b1b07240e90d8c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
