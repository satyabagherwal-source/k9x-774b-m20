# Candidate Directive: [CD-DV5J] make temporary writeback staging optional and seal build scratch

<!-- PROVENANCE_START
{
  "source_repository": "alibaba/zvec",
  "source_url": "https://github.com/alibaba/zvec",
  "source_version": "c565d212",
  "license": "Apache-2.0",
  "timestamp": "2026-12-26T15:18:33.463Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-alibaba-zvec",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [alibaba/zvec](https://github.com/alibaba/zvec) (Revision: `c565d212`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-26T15:18:33.463Z`  
> **Learning ID**: `learn-github-alibaba-zvec`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `src/ailego/buffer/vector_page_table.cc`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in alibaba/zvec. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `5c3954a4`: buffer): make temporary writeback staging optional and seal build scratch. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/ailego/buffer/vector_page_table.cc`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
size_t WritebackStagingBytes(bool writable, bool discard_on_close) {
  return writable && !discard_on_close ? kBlockingAioBatchSize * kVectorPageSize
                                       : 0;
}

void ClosePoolFiles(int data_fd, int meta_fd) noexcept {
#if defined(_MSC_VER)
  if (data_fd >= 0) _close(data_fd);
  if (meta_fd >= 0) _close(meta_fd);
#else
  if (data_fd >= 0) ::close(data_fd);
  if (meta_fd >= 0) ::close(meta_fd);
#endif
}

  ClosePoolFiles(fd_, meta_fd_);
#if !defined(_WIN32)
VecBufferPool::SealedFile::SealedFile(const VecBufferPool &source)
    : direct_io_(source.direct_io_enabled_) {
  if (!source.writable_ || !source.discard_on_close_)
    throw std::invalid_argument("Expected writable scratch storage");
  data_ = ::fcntl(source.fd_, F_DUPFD_CLOEXEC, 0);
  if (data_ < 0) throw std::runtime_error("Failed to duplicate data fd");
  meta_ = ::fcntl(source.meta_fd_, F_DUPFD_CLOEXEC, 0);
  if (meta_ < 0) {
    ::close(data_);
    throw std::runtime_error("Failed to duplicate metadata fd");
  }
}

VecBufferPool::SealedFile::~SealedFile() {
  ClosePoolFiles(data_, meta_);
}

VecBufferPool::VecBufferPool(const std::string &filename, SealedFile &&file)
    : file_name_(fil
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
#if defined(_MSC_VER)
  _close(fd_);
  _close(meta_fd_);
#else
  close(fd_);
  close(meta_fd_);
#endif
    if (fd_ >= 0) {
#if defined(_MSC_VER)
      _close(fd_);
#else
      ::close(fd_);
#endif
    }
    if (meta_fd_ >= 0) {
#if defined(_MSC_VER)
      _close(meta_fd_);
#else
      ::close(meta_fd_);
#endif
    }
    _close(fd_);
    _close(meta_fd_);
    ::close(fd_);
    ::close(meta_fd_);
    throw std::runtime_error("Failed to stat file: " + filename);
  // Atomic replacement between the two opens must not mix metadata from one
  // file with pages from another. Windows CRT opens prevent deletion while
  // either descriptor is live; POSIX needs an explicit identity check.
    ::close(fd_);
    ::close(meta_fd_);
    throw std::runtime_error("Backing file changed while opening: " + filename);
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `5c3954a4` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-26T15:18:33.461Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798298313461",
    "title": "make temporary writeback staging optional and seal build scratch",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "alibaba/zvec",
    "source_uri": "https://github.com/alibaba/zvec",
    "source_version": "HEAD",
    "content_hash": "8aa253ca2de3527094ca518c2bcdf0a799fa9932001b4d7d67b758f4db223312"
  },
  "evidence_fingerprint": "94110ab92c61e587",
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
        "Direct empirical evidence ratio: 0% (0/2)",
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
        "Harvested/verified timestamp recorded: 2026-12-26T15:18:33.461Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "69211f46187c175223c38b34c8307ae24d492f701ecc4ae6d8a906f3a804c82d"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
