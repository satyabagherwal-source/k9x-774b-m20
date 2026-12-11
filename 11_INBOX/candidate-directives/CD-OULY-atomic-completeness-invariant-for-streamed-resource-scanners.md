# Candidate Directive: [CD-OULY] Atomic Completeness Invariant for Streamed Resource Scanners

<!-- PROVENANCE_START
{
  "source_repository": "nats-io/nats.go",
  "source_url": "https://github.com/nats-io/nats.go",
  "source_version": "9668b88d",
  "license": "Apache-2.0",
  "timestamp": "2026-12-11T09:12:07.415Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nats-io-nats-go",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nats-io/nats.go](https://github.com/nats-io/nats.go) (Revision: `9668b88d`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-11T09:12:07.415Z`  
> **Learning ID**: `learn-github-nats-io-nats-go`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
	if err != nil {
		// Scan was interrupted: PURGE NOTHING and abort
		return err
	}

	// Safe to proceed with destructive execution
	for _, entry := range deleteMarkers {
		if err := kv.purgeEntry(ctx, entry); err != nil {
			return err
		}
	}
	return nil
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Direct channel iteration over live stream before deletion.
// If the connection drops mid-scan, the channel closes, the loop breaks normally,
// and partial purges run against incomplete data while returning nil error!
var deleteMarkers []KeyValueEntry
for entry := range watcher.Updates() {
    if entry == nil {
        break
    }
    if entry.Operation() == KeyValueDelete {
        deleteMarkers = append(deleteMarkers, entry)
    }
}
// DANGER: If watcher closed due to ctx cancellation, err is ignored,
// and this runs destructively against partial data.
for _, entry := range deleteMarkers {
    kv.purgeEntry(ctx, entry)
}
return nil
```

**VERIFICATION METHOD**:
Inject early context cancellation and mock transport disconnects during the stream scan. Assert that:
1. `PurgeDeletes` returns non-nil error matching `context.Canceled` or `ErrKeyWatcherClosed`.
2. Total deleted records count remains exactly 0.
3. No intermediate delete markers were dispatched to the stream.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-11T09:12:07.413Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796980327413",
    "title": "Atomic Completeness Invariant for Streamed Resource Scanners",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "nats-io/nats.go",
    "source_uri": "https://github.com/nats-io/nats.go",
    "source_version": "HEAD",
    "content_hash": "508e21ca72037b33651c86b706516ff5db32ca863a1a1bedeb697b31ed3b9063"
  },
  "evidence_fingerprint": "ece9d10e7392fc66",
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
        "Direct empirical evidence ratio: 0% (0/1)",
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
        "Expresses generalized engineering invariants (3 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-11T09:12:07.413Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "525670dc3a15a83f4cd494b0e9642b5ba8d8b6efe0ce7e17c80ad59efd028609"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
