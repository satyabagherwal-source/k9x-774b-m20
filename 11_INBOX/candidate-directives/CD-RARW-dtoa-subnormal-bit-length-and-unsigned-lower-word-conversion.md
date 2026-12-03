# Candidate Directive: [CD-RARW] DToA subnormal bit length and unsigned lower-word conversion.

<!-- PROVENANCE_START
{
  "source_repository": "google/closure-compiler",
  "source_url": "https://github.com/google/closure-compiler",
  "source_version": "3eb2da18",
  "license": "Apache-2.0",
  "timestamp": "2026-12-03T07:36:41.036Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-google-closure-compiler",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [google/closure-compiler](https://github.com/google/closure-compiler) (Revision: `3eb2da18`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-03T07:36:41.036Z`  
> **Learning ID**: `learn-github-google-closure-compiler`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `src/com/google/javascript/rhino/dtoa/DToA.java`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in google/closure-compiler. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `247de55e`: DToA subnormal bit length and unsigned lower-word conversion.. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing JavaScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/com/google/javascript/rhino/dtoa/DToA.java`.

**VERIFIED IMPLEMENTATION PATTERN**:
```javascript
// Verified production-grade fix pattern:
        y |= z << (32 - k);
      }
      stuffBits(dbl_bits, 4, y);
      // Match Gay's dtoa.c `hi0bits(x[i - 1])`: read the highest nonzero 32-bit word (`z` when
      // nonzero, otherwise the shifted/merged lower word `y`).
      bits[0] = 32 * i - hi0bits(z != 0 ? z : y);
      // Treat word1(d) as unsigned 32-bit (matching ULong in Gay's dtoa.c) so i == 32 subnormals
      // with bit 31 set do not sign-extend to a negative long and make d2 negative.
      long loWord = Integer.toUnsignedLong(word1(d));
      x = (i > 32) ? ((long) word0(d)) << (64 - i) | (loWord >>> (i - 32)) : loWord << (32 - i);
```

**NEGATIVE CONSTRAINT**:
```javascript
// Induced defect failure mode:
        stuffBits(dbl_bits, 4, y | z << (32 - k));
      } else stuffBits(dbl_bits, 4, y);
      bits[0] = 32 * i - hi0bits(z);
      x =
          (i > 32)
              ? ((long) word0(d)) << (64 - i) | word1(d) >>> (i - 32)
              : ((long) word1(d)) << (32 - i);
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `247de55e` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-03T07:36:41.034Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.71,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 71%). Source=PASS (TIER_2_OFFICIAL_ECOSYSTEM), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796283401034",
    "title": "DToA subnormal bit length and unsigned lower-word conversion.",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "google/closure-compiler",
    "source_uri": "https://github.com/google/closure-compiler",
    "source_version": "HEAD",
    "content_hash": "a91f034ff85d3624af6e67568139bed70f9b0600f9d47477154e3cbff6e39e44"
  },
  "evidence_fingerprint": "5c7fbcc97293e38f",
  "dimensions": {
    "source_reliability": {
      "status": "PASS",
      "score": 0.75,
      "tier": "TIER_2_OFFICIAL_ECOSYSTEM",
      "findings": [],
      "details": [
        "Source belongs to recognized official ecosystem (TIER_2_OFFICIAL_ECOSYSTEM)",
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
        "Harvested/verified timestamp recorded: 2026-12-03T07:36:41.034Z"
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
  "auth_token": "c8db65ad94ee7552cdfe7ee232a288b96df59db75f6ee1927fe68f18e31038e0"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
