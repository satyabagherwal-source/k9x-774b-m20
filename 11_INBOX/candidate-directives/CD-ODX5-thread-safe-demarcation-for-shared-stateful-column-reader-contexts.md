# Candidate Directive: [CD-ODX5] Thread-Safe Demarcation for Shared Stateful Column Reader Contexts

<!-- PROVENANCE_START
{
  "source_repository": "apache/pinot",
  "source_url": "https://github.com/apache/pinot",
  "source_version": "145a597d",
  "license": "Apache-2.0",
  "timestamp": "2026-12-29T09:41:49.817Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-apache-pinot",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [apache/pinot](https://github.com/apache/pinot) (Revision: `145a597d`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-29T09:41:49.817Z`  
> **Learning ID**: `learn-github-apache-pinot`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
  "validated_at": "2026-12-29T09:41:49.817Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.71,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 71%). Source=PASS (TIER_2_OFFICIAL_ECOSYSTEM), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798537309817",
    "title": "Thread-Safe Demarcation for Shared Stateful Column Reader Contexts",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "apache/pinot",
    "source_uri": "https://github.com/apache/pinot",
    "source_version": "HEAD",
    "content_hash": "79deec5aa8ed397152c5ee9c47cfcdda13a13f6a6d2c5dcc161ea893dd241baf"
  },
  "evidence_fingerprint": "5c7fbcc97293e38f",
  "dimensions": {
    "source_reliability": {
      "status": "PASS",
      "score": 0.75,
      "tier": "TIER_2_OFFICIAL_ECOSYSTEM",
      "findings": [],
      "details": [
        "Source belongs to recognized official ecosystem (TIER_2_OFFICIAL_ECOSYSTEM)",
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
        "Harvested/verified timestamp recorded: 2026-12-29T09:41:49.817Z"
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
  "auth_token": "4bb5958d4a00b838ae169a383b0dac284d5bf4b500ecfafc811901601c9d2da5"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
