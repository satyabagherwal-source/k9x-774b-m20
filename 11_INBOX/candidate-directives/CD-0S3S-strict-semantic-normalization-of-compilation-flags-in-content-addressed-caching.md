# Candidate Directive: [CD-0S3S] Strict Semantic Normalization of Compilation Flags in Content-Addressed Caching

<!-- PROVENANCE_START
{
  "source_repository": "tuist-tuist-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T03:39:49.793Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-tuist-tuist-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tuist-tuist-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T03:39:49.793Z`  
> **Learning ID**: `LEARN-EVO-tuist-tuist-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T03:39:49.959Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797392389959",
    "title": "Strict Semantic Normalization of Compilation Flags in Content-Addressed Caching",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "tuist-tuist-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "e795322fefbeb0738fcbaa9d40e59e8f5db5392e4c2fff97d30ae4fb278ca2f0"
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
        "Harvested/verified timestamp recorded: 2026-12-16T03:39:49.959Z"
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
  "auth_token": "e9611afd62366d158c1d61aa2deb4ef15a5ae3d2f95a8bcecd2a9de3760eb76f"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
