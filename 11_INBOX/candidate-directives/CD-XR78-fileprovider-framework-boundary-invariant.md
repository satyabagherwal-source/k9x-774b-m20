# Candidate Directive: [CD-XR78] FileProvider Framework Boundary Invariant

<!-- PROVENANCE_START
{
  "source_repository": "momenbasel-puremac-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-01T08:16:08.741Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-momenbasel-puremac-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [momenbasel-puremac-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-01T08:16:08.741Z`  
> **Learning ID**: `LEARN-EVO-momenbasel-puremac-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
Filesystem cleaning or traversal engines MUST NOT delete, unlink, move, or rename paths located inside Apple `FileProvider.framework` managed domains (`~/Library/Mobile Documents`, `~/Library/CloudStorage`, or any path component containing `com~apple~`) using standard POSIX filesystem calls (`unlink`, `remove`, `rmdir`). All path resolutions MUST resolve symlinks across all representations of `$HOME` prior to evaluation.

**WHY**:
Cloud sync daemons (`bird`, `cloudd`, `fileproviderd`) maintain an SQLite database tracking the synchronized inode state, content ETags, and metadata snapshots. Standard POSIX `unlink` bypasses the FileProvider VFS plugin hooks. This breaks file provider consistency assertions (e.g., `is_on_disk_but_not_in_FS_Snapshot`), triggering continuous reconciliation loops in `fileproviderd` and degrading Finder file copies from microsecond operations to 10–30 second timeouts per file.

**WHEN TO APPLY**:
Any application, cleanup agent, CLI tool, or daemon running on macOS that inspects or mutates user directories (`~/Library`, `~/Documents`, `~/Desktop`, or temporary caches).

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
import Foundation

public enum CloudProviderGuard {
    /// Resolves canonical and symlinked forms of home directory to evaluate
    /// against provider-owned paths.
    public static func isProviderManaged(
        path: String,
        home: URL = FileManager.default.homeDirectoryForCurrentUser
    ) -> Bool {
        let rawStandardized = (path as NSString).standardizingPath
        let resolvedPath = URL(fileURLWithPath: path).resolvingSymlinksInPath().path

        // Check for cloud provider domain markers anywhere in candidate path
        if rawStandardized.contains("com~apple~") || resolvedPath.contains("com~apple~") {
            return true
        }

        // Canonical forms of home to catch aliased paths
        let homeResolved = home.resolvingSymlinksInPath()
        let homeVariants = Set([
            home.standardizedFileURL.path,
            homeResolved.path,
            homeResolved.standardizedFileURL.path
        ])

        let relativeDenyList = [
            "/Library/Mobile Documents",
            "/Library/CloudStorage",
            "/Library/Application Support/FileProvider",
            "/Library/Application Support/CloudDocs",
            "/Library/Daemon Containers",
            "/Library/Caches/CloudKit",
            "/Library/Caches/com.apple.bird",
            "/Library/Caches/com.apple.cloudkit",
            "/Library/Caches/com.apple.cloudd",
            "/Library/Caches/com.apple.FileProvider"
        ]

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-01T08:16:08.946Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798791368946",
    "title": "FileProvider Framework Boundary Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "momenbasel-puremac-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "87fc7973334055643d15772e8c4004900a3e93d8989f0645b30f6dd163c720ba"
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
        "Harvested/verified timestamp recorded: 2027-01-01T08:16:08.946Z"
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
  "auth_token": "aea7fb6c2b5d0cac3a08ee946f92a0ff2f7140678351e0b7698b4542a6270e19"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
