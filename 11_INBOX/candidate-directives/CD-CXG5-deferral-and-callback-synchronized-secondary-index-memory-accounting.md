# Candidate Directive: [CD-CXG5] Deferral and Callback-Synchronized Secondary Index Memory Accounting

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
Auxiliary multi-stage index sub-readers (such as n-gram models, phrase indexes, or wildcard maps) MUST defer their disk loading until the first explicit predicate evaluation that requires them, and MUST synchronize newly allocated bytes with both local memory trackers and parent container memory trackers via atomic callbacks.

**WHY**:
Pre-loading complex index components (e.g., n-gram dictionaries and n-gram bitmaps) during basic segment open operations leads to memory exhaustion (OOM) on high-cardinality tables, even when incoming queries only require standard equality/range scans. If lazy loading does not invoke memory consumption tracking on the parent reader, the memory tracker becomes stale, leading to runaway processes that evade process memory limits.

**WHEN TO APPLY**:
Sub-indexing systems, inverted indices, full-text tokenizers, and multi-component caching wrappers in database storage engines.

**VERIFIED IMPLEMENTATION PATTERN**:
```cpp
// Verified pattern from be/src/storage/rowset/bitmap_index_reader.cpp & column_reader.cpp
Status BitmapIndexReader::load_ngram(const IndexReadOptions& opts) {
    if (_ngram_dict_meta == nullptr) {
        return Status::OK();
    }
    // Thread-safe one-time load invocation
    return success_once(_ngram_load_once, [&]() { return _do_load_ngram(opts); }).status();
}

Status BitmapIndexReader::_do_load_ngram(const IndexReadOptions& opts) {
    auto dict_reader = std::make_unique<IndexedColumnReader>(*_ngram_dict_meta);
    auto bitmap_reader = std::make_unique<IndexedColumnReader>(*_ngram_bitmap_meta);
    RETURN_IF_ERROR(dict_reader->load(opts));
    RETURN_IF_ERROR(bitmap_reader->load(opts));
    _ngram_dict_column_reader = std::move(dict_reader);
    _ngram_bitmap_column_reader = std::move(bitmap_reader);

    const size_t bytes = _ngram_dict_column_reader->mem_usage() + _ngram_bitmap_column_reader->mem_usage();
    if (_owned_mem_tracker) {
        MEM_TRACKER_SAFE_CONSUME(RuntimeEnv::GetInstance()->bitmap_index_mem_tracker(), bytes);
    } else {
        MEM_TRACKER_SAFE_CONSUME(RuntimeEnv::GetInstance()->builtin_inverted_index_mem_tracker(), bytes);
    }
    // Propagate memory growth to parent reader via callback
    if (_on_ngram_load) {
        _on_ngram_load(bytes);
    }
    return Status::OK();
}
```

**NEGATIVE CONSTRAINT**:
```cpp
// ANTI-PATTERN: Eagerly loading auxiliary index readers during initial index load,
// and failing to notify parent memory-accounting hierarchies.
Status BadBitmapIndexReader::_do_load(const IndexReadOptions& opts, const BitmapIndexPB& meta) {
    // Eagerly loading ngram reader even if the query is a simple equality match!
    if (meta.has_ngram_dict_column()) {
        _ngram_dict_column_reader = std::make_unique<IndexedColumnReader>(meta.ngram_dict_column());
        RETURN_IF_ERROR(_ngram_dict_column_reader->load(opts)); // WASTES MEMORY
    }
    return Status::OK();
}
```

**VERIFICATION METHOD**:
Unit testing memory footprint tracking before and after invoking wildcard lookups:
```cpp
ASSERT_EQ(initial_mem, reader->mem_usage());
ASSERT_OK(iter->seek_dict_by_ngram("target", &bitmap));
ASSERT_GT(reader->mem_usage(), initial_mem);
ASSERT_TRUE(reader->ngram_loaded());
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T09:16:13.013Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.66,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 66%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797671773013",
    "title": "Deferral and Callback-Synchronized Secondary Index Memory Accounting",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "StarRocks/starrocks",
    "source_uri": "https://github.com/StarRocks/starrocks",
    "source_version": "HEAD",
    "content_hash": "0069da62e7ef23f05dd86db09a3dff051cc529176d8cec95b38be7e7cafe773a"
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
        "Harvested/verified timestamp recorded: 2026-12-19T09:16:13.013Z"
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
  "auth_token": "0b8f3ee24304d100da35a6bdd054331832c967a8a8b9ce15df62ee9bc5958b17"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
