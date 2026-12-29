# Candidate Directive: [CD-PC9F] Thread-Safe Demarcation for Shared Stateful Column Reader Contexts

<!-- PROVENANCE_START
{
  "source_repository": "apache-pinot-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-29T09:42:34.107Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-apache-pinot-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [apache-pinot-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-29T09:42:34.107Z`  
> **Learning ID**: `LEARN-EVO-apache-pinot-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When query execution engines share a common reader component (e.g., `PinotSegmentRecordReader`, `RecordCursor`) across multiple concurrent query execution threads, reader methods that mutate internal context state (such as dictionary lookup cursors, decompressed raw block chunks, or chunk offsets) **MUST** synchronize access per-segment or enforce strict thread-local context allocation. A reader context **MUST NOT** share unsynchronized mutable cursor primitives (`dictId`, `firstDocId`, `lastDocId`) across query threads.

**WHY**:
In sorted columnar indices, reader contexts maintain cursor bounds to perform stateful binary searches over contiguous runs. When two queries concurrently evaluate lookup values over a shared segment record reader:
1. Thread A updates the cursor to match docId $X$ (e.g., writes `-1` as an intermediate scan sentinel).
2. Thread B reads the uncommitted or corrupted cursor, returning arbitrary data from an unrelated record.
3. Thread B reads `-1`, triggering an `IndexOutOfBoundsException` and latching the cursor into a broken state (`-1`), causing every subsequent query against that segment to crash permanently until process restart.

**WHEN TO APPLY**:
Applies to storage engines, embedded dimension lookup tables, key-value lookup joins, and columnar record readers where memory optimization techniques bypass full in-memory preloading (`disablePreload = true`).

**VERIFIED IMPLEMENTATION PATTERN**:
```java
// Synchronize access at the per-segment record reader barrier
public class MemoryOptimizedDimensionTable {
    private final Map<String, PinotSegmentRecordReader> _recordReaders;

    public Object getValue(String segmentName, int docId, String columnName) {
        PinotSegmentRecordReader reader = _recordReaders.get(segmentName);
        if (reader == null) {
            throw new IllegalArgumentException("Unknown segment: " + segmentName);
        }
        // Segment-level synchronization ensures thread safety across forward index contexts
        // while allowing concurrent queries on different segments to run unblocked.
        synchronized (reader) {
            return reader.getValue(docId, columnName);
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```java
// ANTI-PATTERN: Direct concurrent access to stateful index reader context
public Object getValue(String segmentName, int docId, String columnName) {
    PinotSegmentRecordReader reader = _recordReaders.get(segmentName);
    // Unsafe: reader's SortedIndexReaderImpl.Context or ChunkCompressionContext 
    // is mutated simultaneously by multiple worker threads.
    return reader.getValue(docId, columnName); 
}
```

**VERIFICATION METHOD**:
Implement concurrent stress testing using `CountDownLatch` and multi-threaded executors ($N \ge 16$ threads) hammering a shared `disablePreload` dimension table with random keys. Assert zero `IndexOutOfBoundsException` failures and 100% value retrieval accuracy across $\ge 1,000,000$ operations.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-29T09:42:34.322Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798537354322",
    "title": "Thread-Safe Demarcation for Shared Stateful Column Reader Contexts",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "apache-pinot-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "79deec5aa8ed397152c5ee9c47cfcdda13a13f6a6d2c5dcc161ea893dd241baf"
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
        "Harvested/verified timestamp recorded: 2026-12-29T09:42:34.322Z"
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
  "auth_token": "1fd7c7492bae5fcb53a8f94e061c5a3b9ca48f58548733caa4d9029b3afc1299"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
