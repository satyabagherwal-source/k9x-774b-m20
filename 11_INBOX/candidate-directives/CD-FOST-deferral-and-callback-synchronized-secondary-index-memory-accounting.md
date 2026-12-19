# Candidate Directive: [CD-FOST] Deferral and Callback-Synchronized Secondary Index Memory Accounting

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
    "title": "Deferral and Callback-Synchronized Secondary Index Memory Accounting",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "starrocks-starrocks-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "c31ec76ab6a7ff333117f2d264fa247daa423282fde3a383bdb5f0d604f1bcbc"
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
  "auth_token": "42ef8a137d268fbfd078d9f5cb9c9f99f9d837c408cc77c15ea69ff167fdc90f"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
