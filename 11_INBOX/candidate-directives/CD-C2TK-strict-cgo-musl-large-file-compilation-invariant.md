# Candidate Directive: [CD-C2TK] Strict CGO-Musl Large-File Compilation Invariant

<!-- PROVENANCE_START
{
  "source_repository": "berty/berty",
  "source_url": "https://github.com/berty/berty",
  "source_version": "86cccc9d",
  "license": "NOASSERTION",
  "timestamp": "2026-12-20T08:07:14.504Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-berty-berty",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [berty/berty](https://github.com/berty/berty) (Revision: `86cccc9d`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-20T08:07:14.504Z`  
> **Learning ID**: `learn-github-berty-berty`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
  "validated_at": "2026-12-20T08:07:14.503Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797754034503",
    "title": "Strict CGO-Musl Large-File Compilation Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "berty/berty",
    "source_uri": "https://github.com/berty/berty",
    "source_version": "HEAD",
    "content_hash": "a36e66fc1a692d7db896306a8541c04e02e9999d32fe7672a9bcffff6332ef89"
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
        "Harvested/verified timestamp recorded: 2026-12-20T08:07:14.503Z"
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
  "auth_token": "c06b1b7e0df9b8fd2388b0d67b4ecad1c14d62efb0f4a440f90bcbcda4967db8"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
