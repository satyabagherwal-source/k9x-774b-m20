# Candidate Directive: [CD-O12Z] RAII File Descriptor Delegation Handshake (`FdGuard` Takeover Invariant)

<!-- PROVENANCE_START
{
  "source_repository": "maotoumao/MusicFree",
  "source_url": "https://github.com/maotoumao/MusicFree",
  "source_version": "c7ba2797",
  "license": "AGPL-3.0",
  "timestamp": "2026-12-30T18:49:05.915Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-maotoumao-musicfree",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [maotoumao/MusicFree](https://github.com/maotoumao/MusicFree) (Revision: `c7ba2797`).  
> **License**: AGPL-3.0 | **Timestamp**: `2026-12-30T18:49:05.915Z`  
> **Learning ID**: `learn-github-maotoumao-musicfree`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When transferring an OS file descriptor from a cross-platform boundary (such as Java/JNI or POSIX system calls) into a C++ streaming library (such as TagLib `FileStream`), the receiving function MUST hold the descriptor in an RAII cleanup guard until the stream object explicitly confirms ownership and valid open state (`isOpen() == true`). The guard MUST be released if and only if stream initialization succeeds.

**WHY**:
If `TagLib::FileStream` fails to allocate memory, encounters an invalid format, or throws an unhandled exception before taking complete ownership of the file descriptor via `fdopen()`, the underlying file descriptor remains open in the host process table. In mobile environments where users batch-scan local media libraries, this leaks hundreds of descriptors, exhausting the Linux process table (`EMFILE: Too many open files`) and crashing the application.

**WHEN TO APPLY**:
All C/C++ native integrations (JNI, NAPI, Rust FFI) accepting raw OS resources (`fd`, `HANDLE`, raw pointers) for handoff to third-party parsing libraries.

**VERIFIED IMPLEMENTATION PATTERN**:
```cpp
// Verified in cpp/taglib-engine/TagEngine.cpp
namespace {
void closeFd(int fd) {
#ifdef _WIN32
    _close(fd);
#else
    ::close(fd);
#endif
}

class FdGuard {
public:
    explicit FdGuard(int fd) : fd_(fd) {}
    ~FdGuard() {
        if (fd_ >= 0) {
            closeFd(fd_);
        }
    }
    void release() { fd_ = -1; }
    FdGuard(const FdGuard&) = delete;
    FdGuard& operator=(const FdGuard&) = delete;
private:
    int fd_;
};
} // namespace

ReadResult readTags(int fd) {
    ReadResult r;
    FdGuard guard(fd); // Guard armed immediately upon entry

    // TagLib FileStream attempts to fdopen and manage lifecycle
    TagLib::FileStream stream(fd, /*openReadOnly*/ true);
    if (!stream.isOpen()) {
        r.err = ErrorCode::NotOpen;
        return r; // guard destructor closes fd safely
    }

    // Handshake successful: TagLib's ~FileStream will call fclose()
    guard.release(); 

    TagLib::FileRef f(&stream);
    if (f.isNull()) {
        r.err = ErrorCode::Unsupported;
        return r; // stream destructor safely closes fd
    }
    
    // Tag parsing proceeds...
    return r;
}
```

**NEGATIVE CONSTRAINT**:
```cpp
// ANTI-PATTERN: Assuming constructor success without RAII fallback
ReadResult readTagsUnsafe(int fd) {
    ReadResult r;
    // CRITICAL LEAK: If TagLib::FileStream throws or fails inside constructor before
    // taking ownership, fd is never closed and leaks permanently in the OS.
    TagLib::FileStream stream(fd, true);
    if (!stream.isOpen()) {
        // Developer forgets close(fd) here or exceptions bypass this line
        r.err = ErrorCode::NotOpen;
        return r;
    }
    // ...
}
```

**VERIFICATION METHOD**:
Execute an automated test harness passing invalid/corrupted file descriptors or non-audio file descriptors into `readTags(fd)`. Query `/proc/self/fd/` on Linux/Android before and after 10,000 iterations to verify that the open file descriptor count remains constant.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-30T18:49:05.914Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798656545914",
    "title": "RAII File Descriptor Delegation Handshake (`FdGuard` Takeover Invariant)",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "maotoumao/MusicFree",
    "source_uri": "https://github.com/maotoumao/MusicFree",
    "source_version": "HEAD",
    "content_hash": "49cc10e49fa5cf3cbaa88a4a75a8f91646188eb2ded42fb25c165fb49dc1512b"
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
        "Harvested/verified timestamp recorded: 2026-12-30T18:49:05.914Z"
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
  "auth_token": "6d7dc08d5e9771a8ff018fde04d20ab4cba7772f26e85d9e9c2f5d5005960638"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
