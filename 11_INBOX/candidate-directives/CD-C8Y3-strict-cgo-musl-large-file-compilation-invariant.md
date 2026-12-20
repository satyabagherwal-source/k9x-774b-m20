# Candidate Directive: [CD-C8Y3] Strict CGO-Musl Large-File Compilation Invariant

<!-- PROVENANCE_START
{
  "source_repository": "berty-berty-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-20T08:07:22.243Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-berty-berty-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [berty-berty-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-20T08:07:22.243Z`  
> **Learning ID**: `LEARN-EVO-berty-berty-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When building Go binaries linking CGO dependencies that interact with 32-bit/64-bit POSIX filesystem APIs (e.g., `go-sqlite3`, `sqlcipher`, `leveldb`) on Musl-based Linux distributions (such as Alpine Linux), `CGO_CFLAGS` **MUST** explicitly define `-D_LARGEFILE64_SOURCE` (or `-D_FILE_OFFSET_BITS=64`).

**WHY**:
Musl libc 1.2.4+ and Alpine Linux enforce 64-bit `off_t` and have removed or strictly aliased legacy `lseek64`, `fstat64`, and `open64` symbols. C libraries expecting GNU libc's transitional largefile APIs compile with hidden symbol resolution defects or fail during linking with `undefined reference to 'lseek64'` or runtime SQLite corruption (`SQLITE_IOERR` / error 10) when mounting volumes across modern filesystems with 64-bit inode representations.

**WHEN TO APPLY**:
Any Dockerfile or CI pipeline building Go binaries with CGO enabled (`CGO_ENABLED=1`) on Alpine/Musl target architectures where embedded databases (SQLite3, SQLCipher) or blockstores are compiled.

**VERIFIED IMPLEMENTATION PATTERN**:
```dockerfile
# Multi-stage CGO Alpine compilation standard
FROM golang:1.26.4-alpine AS builder

RUN apk add --no-cache git gcc musl-dev make binutils-gold

# INVARIANT: Set CGO_CFLAGS to enforce standard 64-bit offset definitions across musl headers
ENV GO111MODULE=on \
    CGO_ENABLED=1 \
    CGO_CFLAGS="-D_LARGEFILE64_SOURCE -D_FILE_OFFSET_BITS=64"

WORKDIR /build
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN go build -ldflags="-s -w" -o /out/engine ./cmd/daemon
```

**NEGATIVE CONSTRAINT**:
```dockerfile
# ANTI-PATTERN: Default Alpine CGO build
FROM golang:alpine AS builder
# VIOLATION: Missing largefile definitions will break sqlcipher/sqlite3
# on filesystems with 64-bit inodes or produce compilation errors on musl
RUN go build -o /out/engine ./cmd/daemon
```

**VERIFICATION METHOD**:
Add an invariant check step in the container CI harness:
```bash
docker run --rm alpine:3.16.2 sh -c '
    nm -u /bin/berty | grep -E "(lseek64|stat64|fstat64)" && {
        echo "FAIL: Unresolved transitional largefile 64-bit symbols found!";
        exit 1;
    } || echo "PASS: Musl 64-bit filesystem invariants satisfied."
'
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-20T08:07:22.442Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797754042442",
    "title": "Strict CGO-Musl Large-File Compilation Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "berty-berty-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "a36e66fc1a692d7db896306a8541c04e02e9999d32fe7672a9bcffff6332ef89"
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
        "Harvested/verified timestamp recorded: 2026-12-20T08:07:22.442Z"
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
  "auth_token": "c49aee29dc21a3859ac34fbaf6d4824c711382c227c58d7f111942a6f70d4c40"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
