# Candidate Directive: [CD-3FJ8] Disambiguation of Nil vs. Empty-Slice Bounds in Key-Range Access Control

<!-- PROVENANCE_START
{
  "source_repository": "etcd-io-etcd-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-15T03:54:13.058Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-etcd-io-etcd-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [etcd-io-etcd-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-15T03:54:13.058Z`  
> **Learning ID**: `LEARN-EVO-etcd-io-etcd-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-15T03:54:13.220Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797306853220",
    "title": "Disambiguation of Nil vs. Empty-Slice Bounds in Key-Range Access Control",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "etcd-io-etcd-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "a45f94d68e806b803b39c4fc4c79f58331149bad588ed0cff64aa2f453a68e88"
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
        "Harvested/verified timestamp recorded: 2026-12-15T03:54:13.220Z"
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
  "auth_token": "7d4bf50221ac3d40dbfa64877cdd3d620b6f3c5a238fcfb8194859f28fc07def"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
