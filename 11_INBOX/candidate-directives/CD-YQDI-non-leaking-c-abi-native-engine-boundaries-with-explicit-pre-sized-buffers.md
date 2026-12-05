# Candidate Directive: [CD-YQDI] Non-Leaking C ABI Native Engine Boundaries with Explicit Pre-Sized Buffers

<!-- PROVENANCE_START
{
  "source_repository": "Minglink/dsh-infinite-gen-5",
  "source_url": "https://github.com/Minglink/dsh-infinite-gen-5",
  "source_version": "1c023464",
  "license": "NOASSERTION",
  "timestamp": "2026-12-05T11:01:45.606Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-minglink-dsh-infinite-gen-5",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [Minglink/dsh-infinite-gen-5](https://github.com/Minglink/dsh-infinite-gen-5) (Revision: `1c023464`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-05T11:01:45.606Z`  
> **Learning ID**: `learn-github-minglink-dsh-infinite-gen-5`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
```

**NEGATIVE CONSTRAINT**:
```cpp
// ANTI-PATTERN: Leaks exceptions, leaks host pointer addresses, unsafe unchecked memory copies
extern "C" const char* unsafe_decode(const uint8_t *code, size_t size, void* internal_obj) {
    // If an exception is thrown here, the managed host crashes unconditionally!
    std::string result = do_heavy_cxx_work(code, size);
    
    // Pointer disclosure vulnerability:
    result += ",\"host_ptr\":" + std::to_string((uintptr_t)internal_obj);
    
    // Returning raw pointer to stack or string internal buffer leads to use-after-free
    return result.c_str(); 
}
```

**VERIFICATION METHOD**:
Run automated memory and fuzzing suites using Google Sanitizers (`ASan`, `UBSan`):
1. Call `ig5_sleigh_decode` passing `nullptr`, zero capacity, and corrupt code bytes.
2. Assert the return code is strictly `1` (buffer query) or `2`/`3` (error code).
3. Throw an artificial internal exception (`throw std::runtime_error("Simulated Fault")`) within the native logic and verify the managed caller receives a JSON error payload with clean process execution and zero core dumps.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T11:01:45.605Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796468505605",
    "title": "Non-Leaking C ABI Native Engine Boundaries with Explicit Pre-Sized Buffers",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "Minglink/dsh-infinite-gen-5",
    "source_uri": "https://github.com/Minglink/dsh-infinite-gen-5",
    "source_version": "HEAD",
    "content_hash": "2212139bfe404d755fbeb47011328dacb42819bd36fad34d261a51009730328e"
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
        "Harvested/verified timestamp recorded: 2026-12-05T11:01:45.605Z"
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
  "auth_token": "9cc454aab7265ef1cd8ef01189d4eb0fb296c5a6385b133b543edac6283d80c6"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
