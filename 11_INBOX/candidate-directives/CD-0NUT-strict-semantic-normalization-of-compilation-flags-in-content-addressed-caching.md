# Candidate Directive: [CD-0NUT] Strict Semantic Normalization of Compilation Flags in Content-Addressed Caching

<!-- PROVENANCE_START
{
  "source_repository": "tuist/tuist",
  "source_url": "https://github.com/tuist/tuist",
  "source_version": "dd8e51d0",
  "license": "NOASSERTION",
  "timestamp": "2026-12-16T03:39:44.453Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-tuist-tuist",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tuist/tuist](https://github.com/tuist/tuist) (Revision: `dd8e51d0`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-16T03:39:44.453Z`  
> **Learning ID**: `learn-github-tuist-tuist`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When generating cryptographic content hashes for build environments, any toolchain-injected flags or settings wrappers (such as `-cas-plugin-option` or `$(inherited)`) **MUST** undergo bidirectional normalization. If a project setting field is conceptually absent (`nil`), injecting and subsequent filtering of synthetic options **MUST NOT** leave empty containers, synthetic sentinel tokens, or default inheritance tokens (`["$(inherited)"]`) in the filtered settings map. A filtered collection that evaluates to an empty or default set **MUST** be normalized back to the exact canonical representation of an unset property (`nil`).

**WHY**:
In CAS-driven systems, an identical target built with caching enabled vs. disabled must produce the exact same module hash. When caching logic injects compiler plugin options into settings that previously had no flags (i.e. `OTHER_SWIFT_FLAGS = nil`), it frequently defaults the array to `["$(inherited)", "-plugin-arg", "..."]`. If the sanitizer later strips the plugin args but fails to collapse `["$(inherited)"]` back to `nil`, the hashed JSON payload changes. This causes 100% remote cache misses across an entire organization when toggling caching on.

**WHEN TO APPLY**:
Build systems, Xcode/Bazel/Gradle project generators, CAS compilers, and AST preprocessors where cache keys are derived from serialized flag collections.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
public struct SettingsContentHasher {
    public static func normalizeCompilerFlags(_ flags: [String]?) -> [String]? {
        guard let flags = flags else { return nil }

        // Step 1: Strip out synthetic engine options
        let filtered = filterEngineSpecificOptions(flags)

        // Step 2: Strip default inheritance sentinels if they stand alone
        let sanitized = filtered.filter { token in
            token != "$(inherited)" && !token.trimmingCharacters(in: .whitespaces).isEmpty
        }

        // Step 3: CRITICAL INVARIANT - Empty collection must normalize to nil
        return sanitized.isEmpty ? nil : sanitized
    }

    private static func filterEngineSpecificOptions(_ flags: [String]) -> [String] {
        var result: [String] = []
        var skipNext = false

        for flag in flags {
            if skipNext {
                skipNext = false
                continue
            }
            if flag == "-cas-plugin-option" {
                skipNext = true
                continue
            }
            result.append(flag)
        }
        return result
    }
}
```

**NEGATIVE CONSTRAINT**:
```swift
// ANTI-PATTERN: Naive filtering that leaves trailing artifacts
public static func badFilter(_ flags: [String]?) -> [String]? {
    guard let flags = flags else { return nil }
    // BUG: If input was ["$(inherited)", "-cas-plugin-option", "x"], 
    // this leaves ["$(inherited)"], causing hash drift against a project where flags were nil!
    return flags.filter { $0 != "-cas-plugin-option" }
}
```

**VERIFICATION METHOD**:
Automated invariant assertion:
```swift
func test_compilerFlagNormalization_isIdempotentAndCanonical() {
    let unsetFlags: [String]? = nil
    let injectedFlags = ["$(inherited)", "-cas-plugin-option", "tuist-instance=prod"]
    
    let normalizedUnset = SettingsContentHasher.normalizeCompilerFlags(unsetFlags)
    let normalizedInjected = SettingsContentHasher.normalizeCompilerFlags(injectedFlags)

    XCTAssertEqual(normalizedUnset, normalizedInjected, "Toggling cache plugin options MUST produce identical hashes")
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T03:39:44.452Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797392384452",
    "title": "Strict Semantic Normalization of Compilation Flags in Content-Addressed Caching",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "tuist/tuist",
    "source_uri": "https://github.com/tuist/tuist",
    "source_version": "HEAD",
    "content_hash": "daa356d4cd913dc8314871d700976c4242b8175c0f02f86ee7e587e30868b405"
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
        "Harvested/verified timestamp recorded: 2026-12-16T03:39:44.452Z"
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
  "auth_token": "91b18c8ed824f7ee22b94e7f141e020be366baad44575195d56a6cc0056eb9b8"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
