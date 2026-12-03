# Candidate Directive: [CD-6JX6] preserve cross-platform index layouts and IVF query parameters

<!-- PROVENANCE_START
{
  "source_repository": "alibaba/zvec",
  "source_url": "https://github.com/alibaba/zvec",
  "source_version": "dafc8db7",
  "license": "Apache-2.0",
  "timestamp": "2026-12-03T06:24:33.883Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-alibaba-zvec",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [alibaba/zvec](https://github.com/alibaba/zvec) (Revision: `dafc8db7`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-03T06:24:33.883Z`  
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
Prevents defects observed in production commit `ed158e2b`: preserve cross-platform index layouts and IVF query parameters. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/ailego/buffer/vector_page_table.cc`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
size_t CachePageCount(size_t end) {
  return end == 0 ? 0 : 1 + (end - 1) / kVectorPageSize;
}

size_t CacheReadBytes(size_t end, size_t offset, size_t capacity) {
  return offset < end ? std::min(capacity, end - offset) : 0;
}

bool CompleteCacheRead(char *buffer, size_t capacity, size_t required,
                       ssize_t received) {
  if (required == 0 || received < 0 ||
      static_cast<size_t>(received) < required) {
    return false;
  }
  if (required < capacity) {
    std::memset(buffer + required, 0, capacity - required);
  }
  return true;
}

  initial_file_size_.store(st.st_size, std::memory_order_relaxed);
  file_size_.store(st.st_size, std::memory_order_release);
  const size_t physical_end = file_size();
  const size_t block_num = CachePageCount(physical_end);
        file_name_.c_str(), physical_end, block_num,
            physical_end);
  assert(length > 0 && CacheReadBytes(file_size(), offset, length) == length);
  const size_t physical_end = std::min(offset + length, file_size());
  const size_t end =
      std::min(physical_end, committed_end_.load(std::memory_order_acquire));
  // A directory can end inside a host page even though the backing file
  // was
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
  file_size_ = st.st_size;
  initial_file_size_ = file_size_;
  const size_t block_num =
      file_size_ == 0 ? 0 : (file_size_ - 1) / kVectorPageSize + 1;
        file_name_.c_str(), file_size_, block_num,
            file_size_);
  assert(length > 0 && offset <= file_size_ && length <= file_size_ - offset);
  const size_t end = std::min(offset + length, file_size_);
  return write(fd_, offset, end);
  if (!has_unaligned_metadata_.load(std::memory_order_acquire)) {
  // Keep shared pages out of both contiguous pwrite runs and io_uring batches.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `ed158e2b` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-03T06:24:33.881Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796279073881",
    "title": "preserve cross-platform index layouts and IVF query parameters",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "alibaba/zvec",
    "source_uri": "https://github.com/alibaba/zvec",
    "source_version": "HEAD",
    "content_hash": "99158eb468229d0c7502ce752687b4cd665bb8b9b80e55d3ca952d59d6ac8b8e"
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
        "Harvested/verified timestamp recorded: 2026-12-03T06:24:33.881Z"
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
  "auth_token": "589eda89567e8fd474dec037e6627a8477f3bb2d0264005e10634fb401e5baf6"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
