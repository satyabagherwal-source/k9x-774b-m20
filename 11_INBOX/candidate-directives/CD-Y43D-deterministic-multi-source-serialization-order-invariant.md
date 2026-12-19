# Candidate Directive: [CD-Y43D] Deterministic Multi-Source Serialization Order Invariant

<!-- PROVENANCE_START
{
  "source_repository": "tuist-tuist-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-19T10:00:40.806Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-tuist-tuist-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tuist-tuist-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-19T10:00:40.806Z`  
> **Learning ID**: `LEARN-EVO-tuist-tuist-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When generating deterministic build configurations, manifests, or project descriptor files (such as `project.pbxproj`, JSON schemas, or Bazel BUILD files) from asynchronous, concurrent, or multi-directory file system walks, the engine MUST explicitly sort all collection elements by their normalized, canonical POSIX paths immediately before mutating the AST or writing to the target stream. The engine MUST NOT rely on filesystem iteration order, stream arrival sequence, or deduplicating set iterations.

**WHY**:
Concurrent directory walks (`TaskGroup`, parallel glob streams) emit paths non-deterministically based on OS kernel scheduling and disk I/O race conditions. If un-sorted collections are converted to XML/plist dictionaries or arrays, the generated output bytes drift between runs. This invalidates upstream build caches, dirties git trees, triggers unnecessary IDE project reloads, and degrades developer experience.

**WHEN TO APPLY**:
Apply in any manifest generation pipeline, AST mapper, or serialization phase where output identity determines cache validity (e.g., Swift XcodeProj generation, Gradle configuration caching, Bazel workspace synthesis).

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Swift 6 / Modern Concurrency Safe Pattern
import Foundation

public struct PBXFileSystemSynchronizedBuildFileExceptionSet: Equatable {
    public let membershipExceptions: [String]
    public let explicitFolders: [String]

    public init(membershipExceptions: [String], explicitFolders: [String]) {
        // Enforce strict lexicographical order on normalized POSIX paths
        self.membershipExceptions = membershipExceptions
            .map { $0.replacingOccurrences(of: "\\", with: "/") }
            .removingDuplicates()
            .sorted(by: <)

        self.explicitFolders = explicitFolders
            .map { $0.replacingOccurrences(of: "\\", with: "/") }
            .removingDuplicates()
            .sorted(by: <)
    }
}

extension Array where Element: Hashable {
    func removingDuplicates() -> [Element] {
        var seen = Set<Element>()
        return filter { seen.insert($0).inserted }
    }
}
```

**NEGATIVE CONSTRAINT**:
```swift
// ANTI-PATTERN: Appending concurrent stream results directly to manifest properties
func mapExceptions(globs: [String], fileSystem: FileSystemProtocol) async throws -> [String] {
    var results: [String] = []
    // CRITICAL HAZARD: TaskGroup yields non-deterministically; writing this directly
    // to project.pbxproj forces hash churn on every execution.
    for glob in globs {
        let matched = try await fileSystem.manifestGlob(pattern: glob)

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T10:00:41.012Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797674441012",
    "title": "Deterministic Multi-Source Serialization Order Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "tuist-tuist-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "d81bfea9578cde87bad71df7de0e1465580a82a6a7fd757a8bdfc5e673d80c01"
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
        "Harvested/verified timestamp recorded: 2026-12-19T10:00:41.013Z"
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
  "auth_token": "2d4a720928f507ba3eddbdb1b14d572c6a32d622924d7359547f4b307b31076d"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
