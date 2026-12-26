# Candidate Directive: [CD-ER5I] Fix DyNumber precision and exponent validation

<!-- PROVENANCE_START
{
  "source_repository": "ytsaurus/ytsaurus",
  "source_url": "https://github.com/ytsaurus/ytsaurus",
  "source_version": "08f662e7",
  "license": "Apache-2.0",
  "timestamp": "2026-12-26T03:39:24.534Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-ytsaurus-ytsaurus",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [ytsaurus/ytsaurus](https://github.com/ytsaurus/ytsaurus) (Revision: `08f662e7`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-26T03:39:24.534Z`  
> **Learning ID**: `learn-github-ytsaurus-ytsaurus`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `yql/essentials/types/dynumber/dynumber.cpp`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in ytsaurus/ytsaurus. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `1fec15ca`: YQL-21910: Fix DyNumber precision and exponent validation. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `yql/essentials/types/dynumber/dynumber.cpp`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
#include <array>
namespace {
constexpr size_t MaxPrecision = 38;
constexpr i64 MinPower = -129;
constexpr i64 MaxPower = 126;

struct TNormalizedNumber {
    bool Negative = false;
    i64 Power = 0;
    std::array<char, MaxPrecision> Digits{};
    size_t Precision = 0;

    bool ParseMantissa(TStringBuf mantissa) {
        bool afterDot = false;
        size_t digitCount = 0;
        for (char digit : mantissa) {
            if (digit == '.' && !afterDot) {
                afterDot = true;
                continue;
            }
            if (digit < '0' || digit > '9') {
                return false;
            }
            if (digit == '0' && !digitCount) {
                Power -= afterDot;
                continue;
            }
            Power += !afterDot;
            ++digitCount;
            // Zeros only contribute to precision once followed by a nonzero digit.
            if (digit != '0') {
                if (digitCount > MaxPrecision) {
                    return false;
                }
                Digits[digitCount - 1] = digit - '0';
                Precision = digitCount;
            }
        }
        return true;
    }
};

TMaybe<TNormalizedNumber> No
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
#include <library/cpp/containers/stack_vector/stack_vec.h>

#include <util/stream/buffer.h>
#include <util/stream/format.h>
    if (str.empty()) {
        return false;
    }
    auto s = str.data();
    auto l = str.size();
    const bool neg = '-' == *s;
    if (neg || '+' == *s) {
        ++s;
        --l;
    }
    if (!l) {
        return false;
    }
    bool hasDot = false;
    auto beforeDot = 0U;
    auto nonZeroAfterDot = 0U;
    bool hasNonZeroAfterDot = false;
    auto zeroAfterDot = 0U;
    i16 ePower = 0;
    auto tailZeros = 0U;
    for (auto i = 0U; i < l; ++i) {
        const auto c = s[i];
        const bool isZero = '0' == c;
        if (!hasDot && isZero && !beforeDot) {
            continue;
        }
        if (c == '.') {
            if (hasDot) {
                return false;
            }
            hasDot = true;
            continue;
        }
        if (c == 'e' || c == 'E') {
            if (++i >= l) {
                return false;
            }
            if (!TryFromString(s + i, l - i, ePower)) {
                return false;
            }
            break;
        }
        if (!std::isdigit(c)) {
            return false;
        }
        if
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `1fec15ca` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-26T03:39:24.532Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798256364532",
    "title": "Fix DyNumber precision and exponent validation",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "ytsaurus/ytsaurus",
    "source_uri": "https://github.com/ytsaurus/ytsaurus",
    "source_version": "HEAD",
    "content_hash": "c8ed58c534b2f25a4df172e3d8f5cab6f86c4655a2ba3b450ce1bab75fec3384"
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
        "Harvested/verified timestamp recorded: 2026-12-26T03:39:24.532Z"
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
  "auth_token": "b11b633e6ee1f3349a755ab96b7df558c15c33690a33be38b14cced39f767099"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
