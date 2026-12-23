# Candidate Directive: [CD-FC3D] retry collection Flush safely during MixCoord failover

<!-- PROVENANCE_START
{
  "source_repository": "milvus-io/milvus",
  "source_url": "https://github.com/milvus-io/milvus",
  "source_version": "77789b22",
  "license": "Apache-2.0",
  "timestamp": "2026-12-23T09:52:45.817Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-milvus-io-milvus",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [milvus-io/milvus](https://github.com/milvus-io/milvus) (Revision: `77789b22`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-23T09:52:45.817Z`  
> **Learning ID**: `learn-github-milvus-io-milvus`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `internal/datacoord/manual_flush_test.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in milvus-io/milvus. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `695720ac`: retry collection Flush safely during MixCoord failover. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `internal/datacoord/manual_flush_test.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	"testing/synctest"
	"github.com/cockroachdb/errors"
	"github.com/milvus-io/milvus/internal/util/streamingutil/status"
					return nil, status.NewOnShutdownError("broadcaster is closing")
				resp, err := server.Flush(ctx, &datapb.FlushRequest{CollectionID: coll.ID, Base: &commonpb.MsgBase{MsgID: 42}})
			require.Equal(t, message.NewCollectionScopedIdempotencyKey(coll.ID, "42"), message.IdempotencyKeyOf(msg))
				require.True(t, resp.GetStatus().GetRetriable())
func TestManualFlushRetryUsesCurrentRPCTime(t *testing.T) {
	m := meta.NewEmptyTestMeta()
	m.AddCollection(&meta.CollectionInfo{ID: 100, VChannelNames: []string{"v1"}})
	m.Segments.SetSegment(1, meta.NewSegmentInfo(&datapb.SegmentInfo{
		ID: 1, CollectionID: 100, InsertChannel: "v1", State: commonpb.SegmentState_Flushed, Level: datapb.SegmentLevel_L1,
	}))
	server := &Server{handler: meta.NewMockHandlerWithMeta(m), meta: m}
	server.stateCode.Store(commonpb.StateCode_Healthy)
	bc := meta.NewMockBroadcastAPIImpl()
	patch := mockey.Mock((*ddl.Callbacks).StartLocalFlushBroadcast).Return(bc, nil).Build()
	defer patch.UnPatch()

	synctest.Test(t, func(t *testing.T) {
		req := &datapb.FlushRequest{CollectionID: 100, Base: &commonpb
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
			broadcastErr := merr.WrapErrServiceUnavailable("broadcast failed")
					return nil, broadcastErr
				resp, err := server.Flush(ctx, &datapb.FlushRequest{CollectionID: coll.ID})
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `695720ac` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-23T09:52:45.815Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798019565815",
    "title": "retry collection Flush safely during MixCoord failover",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "milvus-io/milvus",
    "source_uri": "https://github.com/milvus-io/milvus",
    "source_version": "HEAD",
    "content_hash": "124d19ba8ae2650904b0053cc69544a9ce2bf705d901075f223695717a4b4b38"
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
        "Harvested/verified timestamp recorded: 2026-12-23T09:52:45.815Z"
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
  "auth_token": "1b03b383a2eb0f6bc986124d0696db370a0d0931249ea5a850bc1aa7ba545e08"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
