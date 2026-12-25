# Candidate Directive: [CD-PHON] ReadSeeker Chunk Range Clamping Invariant for Parquet S3/GCS Footers

<!-- PROVENANCE_START
{
  "source_repository": "PeerDB-io/peerdb",
  "source_url": "https://github.com/PeerDB-io/peerdb",
  "source_version": "30619301",
  "license": "AGPL-3.0",
  "timestamp": "2026-12-25T09:36:00.455Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-peerdb-io-peerdb",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [PeerDB-io/peerdb](https://github.com/PeerDB-io/peerdb) (Revision: `30619301`).  
> **License**: AGPL-3.0 | **Timestamp**: `2026-12-25T09:36:00.455Z`  
> **Learning ID**: `learn-github-peerdb-io-peerdb`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
	}

	// Clamp length to avoid requesting past EOF
	if r.offset+length > r.fileSize {
		length = r.fileSize - r.offset
	}

	reader, err := r.getter.NewRangeReader(r.ctx, r.offset, length)
	if err != nil {
		return 0, fmt.Errorf("range request failed at offset %d, len %d: %w", r.offset, length, err)
	}
	defer reader.Close()

	n, err := io.ReadFull(reader, p[:length])
	if err != nil && !errors.Is(err, io.ErrUnexpectedEOF) {
		return n, err
	}
	r.offset += int64(n)
	return n, nil
}

func (r *ObjectSeeker) Seek(offset int64, whence int) (int64, error) {
	var newOffset int64
	switch whence {
	case io.SeekStart:
		newOffset = offset
	case io.SeekCurrent:
		newOffset = r.offset + offset
	case io.SeekEnd:
		newOffset = r.fileSize + offset
	default:
		return 0, fmt.Errorf("invalid whence parameter: %d", whence)
	}

	if newOffset < 0 || newOffset > r.fileSize {
		return 0, fmt.Errorf("invalid seek target: %d (file size: %d)", newOffset, r.fileSize)
	}
	r.offset = newOffset
	return r.offset, nil
}

func (r *ObjectSeeker) ReadAt(p []byte, off int64) (int, error) {
	currentOffset := r.offset
	if _, err := r.Seek(off, io.SeekStart); err != nil {
		return 0, err
	}
	n, err := r.Read(p)
	// Guaranteed offset restoration regardless of read success
	_, _ = r.Seek(currentOffset, io.SeekStart)
	return n, err
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Blindly issuing HTTP range requests without clamping offset to fileSize.
// Generates HTTP 416 responses when reading Parquet footers on empty or zero-byte files.
func (r *ObjectSeeker) UnsafeRead(p []byte) (int, error) {
	reader, err := r.getter.NewRangeReader(r.ctx, r.offset, int64(len(p)))
	if err != nil {
		return 0, err // Returns opaque cloud API error; leaves offset in corrupt state
	}
	defer reader.Close()
	return reader.Read(p)
}
```

**VERIFICATION METHOD**:
Fuzz test `Seek` and `Read` across boundary values: `offset = -1`, `offset = fileSize`, `offset = fileSize + 1000`, `len(p) > fileSize`, ensuring no HTTP requests hit cloud endpoints and `io.EOF` or an explicit boundary validation error is returned.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T09:36:00.454Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798191360454",
    "title": "ReadSeeker Chunk Range Clamping Invariant for Parquet S3/GCS Footers",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "PeerDB-io/peerdb",
    "source_uri": "https://github.com/PeerDB-io/peerdb",
    "source_version": "HEAD",
    "content_hash": "e42ddae641056b6a2d7e5910184f244cf82196289f491542ccac310492bbc590"
  },
  "evidence_fingerprint": "0ea4249640d6d3cc",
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
        "Direct empirical evidence ratio: 0% (0/4)",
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
        "Harvested/verified timestamp recorded: 2026-12-25T09:36:00.454Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "c191423e56d9ce9a0bdeac4e3cf8ac0e4fd94487a7d24a583587262f2cac2faa"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
