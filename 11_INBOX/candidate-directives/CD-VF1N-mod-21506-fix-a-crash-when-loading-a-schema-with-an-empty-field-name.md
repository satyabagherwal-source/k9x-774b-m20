# Candidate Directive: [CD-VF1N] [MOD-21506] Fix a crash when loading a schema with an empty field name

<!-- PROVENANCE_START
{
  "source_repository": "redisearch-redisearch-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-21T20:17:47.033Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-redisearch-redisearch-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [redisearch-redisearch-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-21T20:17:47.033Z`  
> **Learning ID**: `LEARN-EVO-redisearch-redisearch-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain I

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `src/rdb.h`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in RediSearch/RediSearch. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `a5919ebe`: [MOD-21506] Fix a crash when loading a schema with an empty field name. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/rdb.h`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
// Load a string saved with its terminating NUL into an rm_malloc'd copy, and set *len to its length
// without that NUL. The bytes come from RDB or RESTORE input, so a value that is empty or does not
// end in NUL is malformed: it runs cleanup_exp, as a short read does, rather than asserting.
#define LoadStringBufferAlloc_IOErrors(rdb, ptr, len, cleanup_exp) \
  do {                                                             \
    size_t tmp_len;                                                \
    size_t *tmp_len_ptr = len ? len : &tmp_len;                    \
    char *oldbuf = RedisModule_LoadStringBuffer(rdb, tmp_len_ptr); \
    if (RedisModule_IsIOError(rdb)) {                              \
      cleanup_exp;                                                 \
    }                                                              \
    RS_ASSERT(oldbuf);                                             \
    if (*tmp_len_ptr == 0 || oldbuf[*tmp_len_ptr - 1] != '\0') {   \
      RedisModule_Free(oldbuf);                                    \
      cleanup_exp;                                                 \
    }                                                              \
    ptr 
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
#define LoadStringBufferAlloc_IOErrors(rdb, ptr, len, exclude_null_delimiter_from_len, cleanup_exp)  \
do {                                                                \
  size_t tmp_len;                                                   \
  size_t *tmp_len_ptr = len ? len : &tmp_len;                       \
  char *oldbuf = RedisModule_LoadStringBuffer(rdb, tmp_len_ptr);    \
  if (RedisModule_IsIOError(rdb)) {                                 \
    cleanup_exp;                                                    \
  }                                                                 \
  RS_ASSERT(oldbuf);                                                \
  RedisModule_Assert(*tmp_len_ptr);                                 \
  ptr = rm_malloc(*tmp_len_ptr);                                    \
  memcpy(ptr, oldbuf, *tmp_len_ptr);                                \
  *tmp_len_ptr -= exclude_null_delimiter_from_len;                  \
  RedisModule_Free(oldbuf);                                         \

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-21T20:17:47.238Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797884267238",
    "title": "[MOD-21506] Fix a crash when loading a schema with an empty field name",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "redisearch-redisearch-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "94656ef189a973a68bc95460cdf882ed4b2a19a136db30e087a99f8f025ea58f"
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
        "Harvested/verified timestamp recorded: 2026-12-21T20:17:47.239Z"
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
  "auth_token": "4e74dccd58430941b5b38b3dfd6127c3e27b3ebf498a487622398f3357a7cc78"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
