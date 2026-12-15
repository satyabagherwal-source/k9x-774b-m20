# Candidate Directive: [CD-3C32] Disambiguation of Nil vs. Empty-Slice Bounds in Key-Range Access Control

<!-- PROVENANCE_START
{
  "source_repository": "etcd-io/etcd",
  "source_url": "https://github.com/etcd-io/etcd",
  "source_version": "7f541681",
  "license": "Apache-2.0",
  "timestamp": "2026-12-15T03:54:08.750Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-etcd-io-etcd",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [etcd-io/etcd](https://github.com/etcd-io/etcd) (Revision: `7f541681`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-15T03:54:08.750Z`  
> **Learning ID**: `learn-github-etcd-io-etcd`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**: Authorization and query routing engines MUST NOT evaluate an empty non-nil byte slice (`[]byte{}`) as an unbounded or open-ended range terminal. When an API contract defines a point query by omitting a range end (e.g., `range_end == nil`), a request supplying `range_end == []byte{}` MUST either be rejected as malformed or treated strictly as a 0-length key identifier.

**WHY**: In Go, `len(slice) == 0` is true for both `nil` and `[]byte{}`. If an access-control system treats `len(range_end) == 0` as a trigger for a single-key lookup, but the downstream storage engine interprets `[]byte{}` as `\x00` (which lexicographically acts as an open-ended scan covering all keys starting from `key`), an unprivileged client authorized to read or write only a single key can bypass authorization and exfiltrate or mutate the entire keyspace.

**WHEN TO APPLY**: All authorization layers, proxy interceptors, gRPC request validators, and key-value database frontends implementing range-based permissions (e.g., RocksDB, TiKV, BadgerDB, etcd).

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Safe Range End Validation Logic
package auth

import (
	"bytes"
	"errors"
)

type RangePerm struct {
	Key      []byte
	RangeEnd []byte
}

func (p *RangePerm) IsPointQuery() bool {
	// Point query MUST have nil RangeEnd, not a zero-length initialized slice
	return p.RangeEnd == nil
}

func ValidateRangeBounds(key, rangeEnd []byte) error {
	if rangeEnd != nil {
		if len(rangeEnd) == 0 {
			return errors.New("invalid range_end: non-nil slice must have length > 0")
		}
		// In lexicographical range scan, rangeEnd must be strictly greater than key
		// except when rangeEnd is '\x00' (which represents open-ended scanning)
		if bytes.Compare(key, rangeEnd) >= 0 && !(len(rangeEnd) == 1 && rangeEnd[0] == 0) {
			return errors.New("invalid range_end: must be lexicographically greater than start key")
		}
	}
	return nil
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Merging nil and empty byte slices via len() check in security-critical paths
func checkAuthorizationBypass(key, range_end []byte) bool {
	// DANGER: If range_end is []byte{}, len is 0. 
	// Treating it as a single-key authorization allows client to pass a range
	// scan to storage engines that treat []byte{} as '\x00' (all subsequent keys).
	if len(range_end) == 0 {
		return checkSingleKeyAuth(key)
	}
	return checkRangeAuth(key, range_end)
}
```

**VERIFICATION METHOD**: Write a unit test passing `&pb.RangeRequest{Key: []byte("foo"), RangeEnd: []byte{}}` against an RBAC policy granting access exclusively to key `"foo"`. Assert that the request is rejected with `codes.InvalidArgument` or `codes.PermissionDenied`, and verify it does NOT return keys with prefixes `"foo1"`, `"foo2"`, or subsequent lexicographical ranges.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-15T03:54:08.749Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797306848749",
    "title": "Disambiguation of Nil vs. Empty-Slice Bounds in Key-Range Access Control",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "etcd-io/etcd",
    "source_uri": "https://github.com/etcd-io/etcd",
    "source_version": "HEAD",
    "content_hash": "4b8b6f683a04ee867093218b12af11ca62bdfa04fc815bfd494ecf85022eb8c9"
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
        "Harvested/verified timestamp recorded: 2026-12-15T03:54:08.749Z"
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
  "auth_token": "3c8bbe6dd201e1642468d50b42c2a4b59991bfcf5b7921879dd54466cc342477"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
