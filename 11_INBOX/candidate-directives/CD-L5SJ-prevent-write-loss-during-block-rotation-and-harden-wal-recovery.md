# Candidate Directive: [CD-L5SJ] prevent write loss during block rotation and harden WAL recovery

<!-- PROVENANCE_START
{
  "source_repository": "alibaba/zvec",
  "source_url": "https://github.com/alibaba/zvec",
  "source_version": "8507d62e",
  "license": "Apache-2.0",
  "timestamp": "2026-12-14T15:04:11.156Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-alibaba-zvec",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [alibaba/zvec](https://github.com/alibaba/zvec) (Revision: `8507d62e`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-14T15:04:11.156Z`  
> **Learning ID**: `learn-github-alibaba-zvec`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `src/db/index/common/doc.cc`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in alibaba/zvec. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `0b9b76a2`: prevent write loss during block rotation and harden WAL recovery. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/db/index/common/doc.cc`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
#include <algorithm>
#include <limits>
  T result;
  const auto *source = reinterpret_cast<const uint8_t *>(&value);
  auto *destination = reinterpret_cast<uint8_t *>(&result);
  std::reverse_copy(source, source + sizeof(T), destination);
  return result;
uint32_t checked_length(size_t size) {
  if (size > std::numeric_limits<uint32_t>::max()) {
    throw std::length_error("Document length exceeds uint32_t");
  }
  return static_cast<uint32_t>(size);
}
template <typename T>
void write_numeric_vector(std::vector<uint8_t> &buffer,
                          const std::vector<T> &values) {
  write_value_to_buffer(buffer, checked_length(values.size()));
  if (values.empty()) return;
    for (const auto &value : values) {
      write_value_to_buffer(buffer, value);
    }
  } else {
    const auto *bytes = reinterpret_cast<const uint8_t *>(values.data());
    buffer.insert(buffer.end(), bytes, bytes + values.size() * sizeof(T));
class DocBufferReader {
 public:
  DocBufferReader(const uint8_t *data, size_t size)
      : data_(data), remaining_(size) {}

  size_t remaining() const {
    return remaining_;
  }

  template <typename T>
  bool read_native(T &value) {
    return read_bytes(&va
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
  if constexpr (std::is_same_v<T, float16_t>) {
    uint16_t val;
    std::memcpy(&val, static_cast<const void *>(&value), sizeof(val));
    val = ailego_bswap16(val);
    float16_t result;
    std::memcpy(static_cast<void *>(&result), &val, sizeof(result));
    return result;
  } else if constexpr (sizeof(T) == 1) {
    return value;
  } else if constexpr (sizeof(T) == 2) {
    return (value << 8) | ((value >> 8) & 0xFF);
  } else if constexpr (sizeof(T) == 4) {
    return static_cast<T>(ailego_bswap32(static_cast<uint32_t>(value)));
  } else if constexpr (sizeof(T) == 8) {
    return static_cast<T>(ailego_bswap64(static_cast<uint64_t>(value)));
  } else {
    T result = 0;
    for (size_t i = 0; i < sizeof(T); ++i) {
      result |= ((value >> (i * 8)) & 0xFF) << ((sizeof(T) - 1 - i) * 8);
    }
    return result;
  }
template <typename T>
T read_value_from_buffer(const uint8_t *&data) {
  T value;
  std::memcpy(&value, data, sizeof(T));
  data += sizeof(T);
    value = byte_swap<T>(value);
  return value;
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `0b9b76a2` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T15:04:11.154Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797260651154",
    "title": "prevent write loss during block rotation and harden WAL recovery",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "alibaba/zvec",
    "source_uri": "https://github.com/alibaba/zvec",
    "source_version": "HEAD",
    "content_hash": "eed2dee30c36b4cd5744062fb9d51143a7c3183da43fb14c0f95275bc6b7db5c"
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
        "Harvested/verified timestamp recorded: 2026-12-14T15:04:11.154Z"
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
  "auth_token": "0a2857c4062b7b0b83c459fd6a4977253fd1590069cbd14186367b46111b3da2"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
