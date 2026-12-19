# Candidate Directive: [CD-X2NS] Deterministic Multi-Source Serialization Order Invariant

<!-- PROVENANCE_START
{
  "source_repository": "tuist/tuist",
  "source_url": "https://github.com/tuist/tuist",
  "source_version": "216384e6",
  "license": "NOASSERTION",
  "timestamp": "2026-12-19T09:59:52.504Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-tuist-tuist",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tuist/tuist](https://github.com/tuist/tuist) (Revision: `216384e6`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-19T09:59:52.504Z`  
> **Learning ID**: `learn-github-tuist-tuist`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
        results.append(contentsOf: matched)
    }
    return results // Unsorted, order unstable across identical runs!
}
```

**VERIFICATION METHOD**:
Execute idempotency integration tests asserting binary equality across sequential generations:
```bash
tuist generate --no-open
git status --porcelain # MUST return empty
tuist generate --no-open
git status --porcelain # MUST remain 100% clean
cmp -s path/to/project.pbxproj path/to/second_run_project.pbxproj || exit 1
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T09:59:52.501Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797674392501",
    "title": "Deterministic Multi-Source Serialization Order Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "tuist/tuist",
    "source_uri": "https://github.com/tuist/tuist",
    "source_version": "HEAD",
    "content_hash": "0d3865e6f53d9399de53a11c35a42665aa3062271cc13aa01c6923833dfe22d0"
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
        "Harvested/verified timestamp recorded: 2026-12-19T09:59:52.501Z"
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
  "auth_token": "1816daaabb38f2b18b6633373a198cb7c5712eb3724cb0a0c6f7798725ebc4a2"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
