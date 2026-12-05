# Candidate Directive: [CD-ZNH9] Non-Leaking C ABI Native Engine Boundaries with Explicit Pre-Sized Buffers

<!-- PROVENANCE_START
{
  "source_repository": "minglink-dsh-infinite-gen-5-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T11:02:28.324Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-minglink-dsh-infinite-gen-5-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [minglink-dsh-infinite-gen-5-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T11:02:28.324Z`  
> **Learning ID**: `LEARN-EVO-minglink-dsh-infinite-gen-5-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
C/C++ native dynamic libraries exported to higher-level orchestrators (Python, Node.js) MUST NOT throw C++ exceptions across the foreign function interface (FFI) boundary, MUST NOT expose raw host pointers (e.g., internal pointer representations of address spaces), and MUST enforce output size bounds using a two-pass capacity query and atomic buffer fill mechanism (`required_capacity` pattern).

**WHY**:
Unhandled C++ exceptions crossing the C ABI barrier cause undefined behavior, process crashes (`std::terminate`), and core dumps that bypass managed catch blocks. Exposing internal host pointer values via JSON strings causes non-deterministic fingerprints, memory layout disclosure (ASLR bypass), and pointer forgery vulnerabilities.

**WHEN TO APPLY**:
All C/C++ native acceleration extensions bridging native tools (Sleigh, Ghidra Decompiler, LLVM, Capstone, Unicorn) to managed runtimes (Python `ctypes`, Node.js `node-addon-api` / FFI).

**VERIFIED IMPLEMENTATION PATTERN**:
```cpp
// Sourced from adapters/ghidra/native-core/ig5_sleigh.cpp
#include <cstring>
#include <string>
#include <mutex>
#include <cstdint>

extern "C" int ig5_sleigh_decode(
    const uint8_t *code, size_t code_size,
    char *output_buf, size_t capacity, size_t *required_size) noexcept 
{
    if (!required_size) return 2; // Invalid arguments

    std::string serialized_json;
    try {
        // Enforce input bounded budgets
        if (!code || code_size == 0 || code_size > 1024 * 1024) {
            serialized_json = "{\"ok\":false,\"error\":\"Input buffer bounds exceeded\"}";
        } else {
            // Emulate decoding while preventing host pointer leakage
            // BAD:  json += std::to_string(reinterpret_cast<uintptr_t>(space_ptr));
            // GOOD: Use deterministic identifiers or abstract names:
            std::string space_name = "ram"; // Abstract space name
            serialized_json = "{\"ok\":true,\"space\":\"" + space_name + "\"}";
        }
    } catch (const std::exception &ex) {
        serialized_json = std::string("{\"ok\":false,\"error\":\"") + ex.what() + "\"}";
    } catch (...) {
        serialized_json = "{\"ok\":false,\"error\":\"Native unexpected fatal error\"}";
    }

    *required_size = serialized_json.size() + 1;
    if (!output_buf || capacity < *required_size) {
        return 1; // Insufficient buffer capacity: caller queries required size and reallocates
    }

    std::memcpy(output_buf, serialized_json.c_str(), *required_size);
    return 0; // Success
}

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T11:02:28.508Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796468548508",
    "title": "Non-Leaking C ABI Native Engine Boundaries with Explicit Pre-Sized Buffers",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "minglink-dsh-infinite-gen-5-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "f1d747874905ae7e5767b0fe20621bf3bfea5d1d05c68e17207fa54ddf0784f0"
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
        "Harvested/verified timestamp recorded: 2026-12-05T11:02:28.508Z"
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
  "auth_token": "93d41b0e948d2bf95c60f07ba7926df951e5b90dfb10bd2bc15de879a09342f4"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
