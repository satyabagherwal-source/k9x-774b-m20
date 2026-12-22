# Candidate Directive: [CD-Z7FJ] harden FTS/segment concurrency, DDL scan, and GroupBy validation

<!-- PROVENANCE_START
{
  "source_repository": "alibaba/zvec",
  "source_url": "https://github.com/alibaba/zvec",
  "source_version": "77cb6a06",
  "license": "Apache-2.0",
  "timestamp": "2026-12-22T05:12:36.703Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-alibaba-zvec",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [alibaba/zvec](https://github.com/alibaba/zvec) (Revision: `77cb6a06`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-22T05:12:36.703Z`  
> **Learning ID**: `learn-github-alibaba-zvec`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `src/db/collection.cc`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in alibaba/zvec. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `99dbc122`: db): harden FTS/segment concurrency, DDL scan, and GroupBy validation. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/db/collection.cc`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
#include "db/sqlengine/analyzer/query_analyzer.h"
  const SearchQuery *exec_query = &query;
  std::optional<SearchQuery> sanitized_query;
  if (need_sanitize) {
    // Sparse needs sanitization: make a mutable copy and sort indices in place.
    sanitized_query.emplace(query);
    auto ss = sanitize_sparse_vector(sanitized_query->target_, field_schema);
    CHECK_RETURN_STATUS_EXPECTED(ss);
    exec_query = &sanitized_query.value();
  for (int attempt = 0; attempt < 2; ++attempt) {
    const bool started_without_deletions =
        !options_.read_only_ && delete_store_ && delete_store_->empty();
    auto segments = get_all_segments();
    // FTS expressions still require validation when the collection is empty.
    if (segments.empty() && !exec_query->target_.get_fts_clause()) {
      return DocPtrList();
    }
    auto result = sql_engine_->execute(schema_, *exec_query, segments);
    if (attempt == 0 && result.has_value() && started_without_deletions &&
        !delete_store_->empty()) {
      // The first deletion arrived while this query ran unfiltered; reacquire
      // segments and rebuild the whole plan once with active delete filters.
      continue;
    }
    return resul
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:

  auto segments = get_all_segments();
  // FTS expressions still require validation when the collection is empty.
  if (segments.empty() && !query.target_.get_fts_clause()) {
    return DocPtrList();
  if (!need_sanitize) {
    return sql_engine_->execute(schema_, query, segments);
  }
  // Sparse needs sanitization: make a mutable copy and sort indices in place.
  SearchQuery sanitized_query = query;
  auto ss = sanitize_sparse_vector(sanitized_query.target_, field_schema);
  CHECK_RETURN_STATUS_EXPECTED(ss);
  return sql_engine_->execute(schema_, std::move(sanitized_query), segments);
  auto segments = get_all_segments();

  auto execute_query = [&](SearchQuery &pending) -> Result<DocPtrList> {
    auto engine = sqlengine::SQLEngine::create(std::make_shared<Profiler>());
    return engine->execute(schema_, std::move(pending), segments);
  };
  std::vector<Result<DocPtrList>> results(pending_queries.size());
  // Single-segment queries have no segment-level fanout; multi-segment queries
  // already use the query pool per sub-query.
  if (segments.size() == 1) {
    auto group = GlobalResource::Instance().query_thread_pool()->make_group();
    for (size_t i = 0; i < pending_queri
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `99dbc122` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-22T05:12:36.701Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797916356701",
    "title": "harden FTS/segment concurrency, DDL scan, and GroupBy validation",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "alibaba/zvec",
    "source_uri": "https://github.com/alibaba/zvec",
    "source_version": "HEAD",
    "content_hash": "f6c8569846bb74f6af02e1d243136f93af435d7478e5586436f983a5b3b3e489"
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
        "Harvested/verified timestamp recorded: 2026-12-22T05:12:36.701Z"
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
  "auth_token": "86abfad34657bfad98f27e07334a670e63cb0e8c47524959971c0fa5f4084ef7"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
