# Candidate Directive: [CD-QUI3] Atomic Completeness Invariant for Streamed Resource Scanners

<!-- PROVENANCE_START
{
  "source_repository": "nats-io-nats.go-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-11T09:13:40.435Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-nats-io-nats.go-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nats-io-nats.go-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-11T09:13:40.435Z`  
> **Learning ID**: `LEARN-EVO-nats-io-nats.go-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
Any operation that scans an asynchronous stream or watcher channel to identify items for subsequent destructive mutations (such as deletion, purging, or pruning) MUST NOT initiate execution if the scan loop terminates prematurely due to context cancellation, socket disconnection, or channel closure. The scanner MUST require an explicit end-of-snapshot terminal marker, and MUST abort with a clean error without executing any partial mutations.

**WHY**:
Ranging directly over an asynchronous stream channel (`for item := range ch`) treats channel closure identical to normal completion. If network degradation, client disconnection, or context cancellation drops the channel before all stream metadata is read, the consumer will observe an apparent "clean finish", retain an incomplete list of targets, and execute destructive operations on partial state. In storage/KV engines, this leads to silent partial purges and orphaned or corrupt data.

**WHEN TO APPLY**:
Apply to any distributed storage engine, key-value watcher, message consumer, or database prune routine where a scan phase precedes a destructive mutation phase.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// collectKVSnapshot reads through the initial-values marker and always stops
// the watcher. An interrupted snapshot must not return partial results.
// If keep is not nil, only the entries it accepts are returned.
func collectKVSnapshot(ctx context.Context, watcher KeyWatcher, keep func(KeyValueEntry) bool) ([]KeyValueEntry, error) {
	defer watcher.Stop()
	updates := watcher.Updates()
	var entries []KeyValueEntry
	for {
		select {
		case <-ctx.Done():
			return nil, ctx.Err()
		case entry, ok := <-updates:
			if !ok {
				return nil, ErrKeyWatcherClosed
			}
			// nil entry is the protocol sentinel signaling the initial scan is complete
			if entry == nil {
				return entries, nil
			}
			if keep == nil || keep(entry) {
				entries = append(entries, entry)
			}
		}
	}
}

// PurgeDeletes consumes the snapshot safely before triggering destructive updates.
func (kv *kvs) PurgeDeletes(ctx context.Context, opts ...KVPurgeOpt) error {
	watcher, err := kv.WatchAll(ctx, IgnoreDeletes())
	if err != nil {
		return err
	}

	// Must collect delete markers completely before issuing any delete operations
	deleteMarkers, err := collectKVSnapshot(ctx, watcher, func(entry KeyValueEntry) bool {
		op := entry.Operation()
		return op == KeyValueDelete || op == KeyValuePurge
	})

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-11T09:13:40.586Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796980420586",
    "title": "Atomic Completeness Invariant for Streamed Resource Scanners",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "nats-io-nats.go-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "2ae38f72d545070dafc98a7224d703132a272ffe297156c11c12231eae522e63"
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
        "Expresses generalized engineering invariants (3 architectural markers)",
        "Explicit WHEN TO APPLY scope defined"
      ]
    },
    "completeness": {
      "status": "PASS",
      "score": 0.85,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-11T09:13:40.586Z"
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
  "auth_token": "ccfe35291b51e11a757c65214a2b58addfb0c74fbae7bac5044ceeecdeaa4e7b"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
