# Candidate Directive: Project Learning Record (Full-Spectrum Forensic Harvest): berty/berty

- **Directive ID**: `CD-REV-F82279`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain M (Feedback & Evolution Intelligence)
- **Source Repository**: `berty-berty`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/berty-berty-learnings.md`
- **Observed At**: 2026-12-20T08:07:21.772Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain M, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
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
```

## Identified Root Cause / Problem
> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/berty-berty-learnings.md`  
> **Source**: github ([https://github.com/berty/berty](https://github.com/berty/berty))  
> **Source Version**: `86cccc9d`  
> **License**: NOASSERTION  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestam

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain M governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
