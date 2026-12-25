# Candidate Directive: [CD-QMI2] ReadSeeker Chunk Range Clamping Invariant for Parquet S3/GCS Footers

<!-- PROVENANCE_START
{
  "source_repository": "peerdb-io-peerdb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-25T09:36:53.077Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-peerdb-io-peerdb-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [peerdb-io-peerdb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-25T09:36:53.077Z`  
> **Learning ID**: `LEARN-EVO-peerdb-io-peerdb-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
Implementations of `io.ReadSeeker` or `io.ReaderAt` backed by cloud object storage range requests (GCS/S3) MUST validate offset and length against the underlying object's known immutable size before initiating an HTTP range request, and MUST return `io.EOF` or an explicit boundary error when `offset >= fileSize`.

**WHY**:
Reading metadata from columnar formats (Parquet footer parsing via `parquet.ReaderAtSeeker`) requires seeking to the tail of the remote file to extract the 4-byte magic word and metadata length. If an object seeker executes an unbounded range calculation or fails to validate `offset + length <= fileSize`, cloud storage APIs return HTTP 416 (Range Not Satisfiable), throwing generic, unparseable network errors that crash the metadata extraction stage and exhaust worker memory pools.

**WHEN TO APPLY**:
Apply to any custom file reader, virtual filesystem, or block abstraction interacting with AWS S3, Google Cloud Storage, or Azure Blob Storage executing byte-level seeks on columnar (Parquet/ORC) or indexed data.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
package storageutils

import (
	"context"
	"errors"
	"fmt"
	"io"
)

type RangeGetter interface {
	NewRangeReader(ctx context.Context, offset, length int64) (io.ReadCloser, error)
}

type ObjectSeeker struct {
	ctx      context.Context
	getter   RangeGetter
	fileSize int64
	offset   int64
}

func NewObjectSeeker(ctx context.Context, getter RangeGetter, fileSize int64) *ObjectSeeker {
	return &ObjectSeeker{
		ctx:      ctx,
		getter:   getter,
		fileSize: fileSize,
		offset:   0,
	}
}

func (r *ObjectSeeker) Read(p []byte) (int, error) {
	length := int64(len(p))
	if length == 0 {
		return 0, nil
	}

	// Boundary Guard: Prevent HTTP 416 Range Not Satisfiable
	if r.offset < 0 || r.offset >= r.fileSize {
		return 0, io.EOF

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T09:36:53.353Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798191413353",
    "title": "ReadSeeker Chunk Range Clamping Invariant for Parquet S3/GCS Footers",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "peerdb-io-peerdb-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "92e5ff378a016044eb965ad51b8add6f5033f92abc95ae9d98bcb40bcbc0cf5e"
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
        "Harvested/verified timestamp recorded: 2026-12-25T09:36:53.353Z"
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
  "auth_token": "f2b41217ac0fdfa702acd15ad207f8195f75f6c8c91ed1b08cd5df5e8df28f93"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
